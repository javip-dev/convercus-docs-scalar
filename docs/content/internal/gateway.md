# Gateway

The Gateway is the single entry point for all Convercus API traffic. Built on [KrakenD](https://www.krakend.io/), it owns JWT validation, role-based access enforcement, optional API-key authentication, CORS and security headers, and a small number of composite responses such as the account-details aggregation. All route definitions live in version-controlled JSON settings files that are compiled into a flat, environment-specific KrakenD config before deployment. Clients — both end-user mobile apps and backend service integrations — talk exclusively to the gateway and never reach downstream services directly.

## Service or Surface Summary

The gateway exists to:

- enforce authentication and authorization at the network edge before any request reaches a backend service
- route requests to the correct downstream service based on path, method, and program context
- compile environment-specific routing configurations from a template-driven build pipeline
- aggregate multiple backend calls into unified composite responses (account details)
- publish tracking events to Kafka for selected resource-read endpoints
- expose a consistent CORS and security header policy to all callers
- provide the API-key authentication path used by operator-level integrations

The gateway does not implement business logic. It is a routing and auth layer, and all data ownership lives in the services behind it.

## Architecture Overview

```mermaid
flowchart LR
    Client[Client / mobile app / integration] --> GW[KrakenD Gateway]

    GW --> Auth[krakend-auth plugin\nJWT + roles + API key]
    Auth --> JWK[gateway-jwk\nJWKS endpoint]

    GW --> AccountCore[account-core]
    GW --> MembershipCore[membership-core]
    GW --> UserCore[user-core-v2]
    GW --> RatingEngine[ratingengine]
    GW --> ProgramCore[program-core]
    GW --> CouponCore[coupon-core]
    GW --> AuthAdmin[auth-admin-core]
    GW --> WorkflowSvc[workflow-service]
    GW --> Newsfeed[user-app-newsfeed]
    GW --> TrackingSvc[tracking-service]
    GW --> AiHub[ai-hub-mcp]
    GW --> OtherSvcs[other backend services]

    GW -->|tracking events| Kafka[(Kafka\ntracking-event topic)]
```

The gateway runs as a stateless container. The `krakend-auth` plugin is loaded at startup from compiled `.so` files in `config/plugins/`. Custom response modifiers such as `krakend-account-modifier` run inline during the proxy pipeline. No persistent state is held in the gateway process itself.

## What This Domain Owns

This domain owns:

- the compiled gateway configuration for every environment (`config-out/gateway-krakend-<env>.json`)
- the endpoint template pipeline (`config/templates/`, `config/settings/`, `config/krakend.json`)
- the custom Go plugins that handle auth, tracking, response shaping, and error normalization
- the composite account-details responses for `GET /v2/accountdetails/{account_id}` and `GET /v3/accountdetails/{account_id}`
- CORS policy, security headers, and global timeout defaults
- the mapping of `x-api-key` values to program, username, and role claims

This domain does not own:

- any business data — accounts, coupons, memberships, users, and programs all live in their respective services
- JWT issuance or user identity management — tokens are issued upstream and validated here against the JWKS served by `gateway-jwk`
- Kafka topic management or the downstream consumers of tracking events

## Main Flows

### Template-Driven Route Compilation

Every deployable gateway configuration is generated, not hand-written. The `config/krakend.json` root file references a library of Go templates (`config/templates/`) and a set of per-controller settings files (`config/settings/`). Each settings file is a JSON document — for example `config/settings/workflow_v2.json` or `config/settings/accountdetails.json` — that declares a `host`, an `auth` block, and an array of `endpoints`. The top-level krakend.json renders these controllers through `endpoints.tmpl` and `endpoint.tmpl`, which expand auth config, tracking flags, response modifiers, and backend wiring from the per-controller data.

Running `make compile-all` renders four environment-specific output files into `config-out/`:

- `gateway-krakend-local.json`
- `gateway-krakend-integration.json`
- `gateway-krakend-staging.json`
- `gateway-krakend-production.json`

These compiled artifacts are committed to the repository. CI validates them with `make check-config-all`, which runs KrakenD's own `check -tlc` against each compiled file.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Make as make compile-all
    participant Docker as KrakenD container
    participant FS as config-out/

    Dev->>Make: make compile-all
    loop for each ENV in local, integration, staging, production
        Make->>Docker: docker run krakend check -c krakend.json --env-file envs/<ENV>.env
        Docker->>Docker: render templates + inject env vars
        Docker->>FS: write gateway-krakend-<ENV>.json
        Make->>Make: make format (python json.tool)
    end
    Dev->>Dev: commit config-out/ artifacts
```

The env files at `envs/local.env`, `envs/integration.env`, `envs/staging.env`, and `envs/production.env` supply the service host URLs, JWKS URL, log level, port, API keys, and force-update version maps that are substituted into the compiled output.

### Authenticated API Routing

Every route rendered through `config/templates/endpoint.tmpl` runs the `krakend-auth` plugin (`go-plugins/krakend-auth/`) as a request modifier before the backend call is made. The plugin performs the following steps in order:

1. Reads the `Authorization: Bearer <token>` header.
2. If no bearer token is present and `authApiKeyEnabled` is true for the endpoint, reads `x-api-key` and maps it to a synthetic `program`, `username`, and `roles` using the inline key-to-claims table in the compiled config.
3. Parses and validates the JWT against the JWKS fetched from `SERVICE_URL_JWKS/.well-known/jwks.json`. The JWKS is refreshed on an hourly interval and immediately on unknown KID.
4. Extracts `organization` → `program`, `sub` → `username`, `authorities` → `roles`, `accountId`, `userId`, and `partnerId` from token claims and injects them as downstream request headers.
5. Checks that the caller holds at least one of the roles listed in the endpoint's `auth.roles` array.
6. If `checkAccountId` is configured, verifies that the `{account_id}` path param matches the `accountId` claim (bypassed for `PROGRAM_MANAGER` and `OPERATOR`).
7. If `checkUserId` is configured, verifies that the `{user_id}` path param matches the `userId` claim.
8. If `rolesAllowPartner` is configured, adds a preliminary backend call to `program-core` (`GET /v2/programs/interactionpoints`) through the `krakend-allow-partner` plugin to validate partner access before routing to the primary backend.
9. If `user_app_force_update` is set and the caller identifies as `interactionId: userapp`, compares `x-app-version` against the configured minimum and returns HTTP 426 if the client is too old.

Failed checks return either HTTP 401 (`Unauthorized`) or HTTP 403 (`Not enough privileges`) with a structured JSON body, and the error is recorded as an APM transaction via Elastic APM.

```mermaid
sequenceDiagram
    participant Client
    participant GW as KrakenD endpoint
    participant Auth as krakend-auth plugin
    participant JWK as gateway-jwk
    participant Backend as Downstream service

    Client->>GW: HTTP request + Authorization header
    GW->>Auth: request modifier (pre-backend)
    Auth->>JWK: fetch JWKS (cached, refreshed hourly)
    Auth->>Auth: parse + validate JWT
    Auth->>Auth: check roles, accountId, userId, partner
    alt auth passes
        Auth-->>GW: enriched request (program, roles, account-id headers)
        GW->>Backend: proxied request
        Backend-->>GW: response
        GW-->>Client: response
    else auth fails
        Auth-->>GW: HTTPResponseError (401 or 403)
        GW-->>Client: error JSON
    end
```

### Composite Account Details

The `GET /v2/accountdetails/{account_id}` and `GET /v3/accountdetails/{account_id}` endpoints are the gateway's most complex routes. They are defined in `config/settings/accountdetails.json` and use KrakenD's sequential proxy mode to fan out across multiple backends and reshape the merged response with the `krakend-account-modifier` plugin.

For **v2**, the sequence is:

1. Call `account-core` at `GET /v2/accounts/{account_id}/details` — the account record including `accountId` and `userIds`.
2. Call `membership-core` at `GET /v2/accounts/{resp0_accountId}/memberships` — membership records using the `accountId` from step 1.
3. Call `user-core-v2` at `GET /v2/users?users={resp0_userIds}` — user records for the user IDs extracted from memberships.

The `krakend-account-modifier-membership-response` plugin extracts `userId` values from the membership list and writes them into a `userIds` field so step 3 can reference them via KrakenD's sequential response interpolation. The `krakend-account-modifier-accountDetails-response` plugin merges user data into the membership objects, removes intermediate fields (`userIds`, `users`, `accountId`, `createdAt`), and returns a unified payload.

For **v3**, a fourth backend call is added:

4. Call `ratingengine` at `GET /v2/accounts/{resp0_accountId}/ratinglevels` — grouped under the `ratingLevel` key.

```mermaid
sequenceDiagram
    participant Client
    participant GW as Gateway
    participant AC as account-core
    participant MC as membership-core
    participant UC as user-core-v2
    participant RE as ratingengine (v3 only)
    participant Modifier as krakend-account-modifier

    Client->>GW: GET /v2/accountdetails/{account_id}
    GW->>AC: GET /v2/accounts/{account_id}/details
    AC-->>GW: account record (accountId, userIds)
    GW->>MC: GET /v2/accounts/{accountId}/memberships
    MC-->>GW: memberships list
    GW->>Modifier: membership-response → extract userIds
    GW->>UC: GET /v2/users?users={userIds}
    UC-->>GW: user records
    GW->>Modifier: accountDetails-response → merge + clean
    GW-->>Client: unified account-details payload

    Note over GW,RE: v3 adds a fourth call to ratingengine
```

### Tracking-Enabled Reads

Selected GET endpoints carry a `"tracking"` block in their settings file. For example, `config/settings/userapp_newsfeed.json` adds tracking to `GET /newsfeed-service/posts/{id}`, `GET /newsfeed-service/v2/newsfeeds/{id}`, and `GET /newsfeed-service/v3/newsfeeds/{id}` with `eventType: post-opened`. Any endpoint with a `tracking` block gets two extra behaviors baked in at compile time by `endpoint.tmpl`:

- The `krakend-tracking` request modifier plugin (`go-plugins/krakend-tracking/`) runs before the backend call. It reads the resource ID from path params and the `account-id` from the auth-injected header, computes a hex-encoded `tracking-id`, and injects `Tracking-Id`, `Resource-Id`, `Event-Type`, and `Tracking-Roles` headers.
- A second backend target is added pointing at `kafka://` with `backend/pubsub/publisher` config that publishes to the `tracking-event` topic. This runs in parallel with the primary backend call through KrakenD's sequential proxy with `return_error_details` so a Kafka failure does not silently drop the real backend response.

```mermaid
sequenceDiagram
    participant Client
    participant GW as Gateway
    participant TrackPlugin as krakend-tracking plugin
    participant Backend as Primary backend
    participant Kafka as Kafka tracking-event

    Client->>GW: GET /newsfeed-service/posts/{id}
    GW->>TrackPlugin: inject Tracking-Id, Resource-Id, Event-Type headers
    GW->>Backend: GET /newsfeed-service/posts/{id}
    GW->>Kafka: publish tracking event (parallel)
    Backend-->>GW: post record
    GW-->>Client: post record
```

### Workflow Run with API Key

The `POST /workflow-service/v2/workflows/{workflowId}/run` endpoint is notable because it is the only workflow-management route that accepts `x-api-key` authentication in addition to bearer tokens. Its settings in `config/settings/workflow_v2.json` set `"authApiKeyEnabled": true` and list a broad role array including `ENDUSER`. This makes it the integration surface for external systems that need to trigger a workflow using a per-program API key rather than a user JWT.

When the `krakend-auth` plugin receives a request with no `Authorization` header but a valid `x-api-key`, it looks up the key in the compiled `authApiKeys` map, which associates each key with a `program`, `username`, and `["OPERATOR"]` role. These values are injected as headers before the request reaches `workflow-service`. From the backend's perspective the request is indistinguishable from a legitimately authenticated operator call.

The endpoint also accepts `force_return_run` and `force_run` as query parameters, which are passed through to workflow-service.

## Participating Services and Repositories

| Service | Why the gateway routes to it |
|---|---|
| `gateway-jwk` | Provides the JWKS endpoint used by the auth plugin to validate bearer tokens. |
| `account-core` | Backs core account routes and the first backend leg of the account-details composite. |
| `membership-core` | Provides membership records in the account-details composite. |
| `user-core-v2` | Provides user records joined into account-details responses. |
| `ratingengine` | Provides rating-level data in the v3 account-details flow. |
| `program-core` | Serves program and partner-related routes; also consulted for partner-aware authorization (`rolesAllowPartner`). |
| `coupon-core` | Serves coupon and account-coupon routes, including tracking-enabled reads. |
| `auth-admin-core` | Handles login and auth-admin routes. |
| `workflow-service` | Serves workflow management and run endpoints, including the API-key-enabled run path. |
| `user-app-newsfeed` | Serves newsfeed routes where selected reads also publish tracking events. |
| `tracking-service` | Serves explicit `/tracking-service` analytics endpoints. |
| `ai-hub-mcp` | Serves the `/mcp/prompt-mcp` admin endpoint. |
| `kafka` | Receives tracking events published by the gateway for selected endpoints. |

The `port-forward` Make target in the Makefile documents the full list of services that must be reachable for a meaningful local environment. It includes additional services such as `transaction-core`, `search-core`, `webhook-service`, `push-notification-service`, `identifier`, `doi-token`, `resourcestore-core`, `mounting`, `connectors`, `device-management`, `productcatalog-core`, `event-service`, and others that the gateway also routes to but are not enumerated in the core dependency list above.

## Sync vs Async Behavior

Synchronous behavior (within the request lifecycle):

- JWT parsing, JWKS fetch on unknown KID, and all auth checks
- All backend proxy calls, including the multi-leg sequential calls for account-details
- Partner-access pre-check via `program-core` when `rolesAllowPartner` is configured
- Response modifier execution (`krakend-account-modifier`, `krakend-change-statuscode`, `krakend-check-errors`)

Asynchronous behavior:

- Kafka tracking-event publication on tracking-enabled endpoints runs as a parallel backend leg within the same request. KrakenD fires it alongside the primary backend call. If Kafka is unavailable, `return_error_details` on the Kafka backend causes the error to surface in logs but the primary response is still returned to the client via `krakend-check-errors-returnError-response`.

There is no persistent state, no queuing, and no out-of-band processing in the gateway process itself.

## Failure Modes and Gotchas

- **Compiled configs must be committed.** Route changes only take effect after running `make compile-all` and committing the resulting `config-out/gateway-krakend-<env>.json` files. Forgetting to commit the compiled output is the most common source of "my route change isn't deployed" confusion.

- **Local development requires many port-forwards.** The `make docker-compose` target runs a local KrakenD container that expects every downstream service to be reachable. Before it is useful, you must run `make port-forward`, which opens roughly 35 `kubectl port-forward` processes against the staging cluster. Kill them all with `make kill-all-port-forward`.

- **`envs/local.env` contains inline tokens and API keys.** This file is intentionally not committed with real secrets in production builds, but treat it with care locally. It contains `USER_APP_FORCE_UPDATE`, `API_KEY_P14`, `API_KEY_CON`, `API_KEY_VCO`, and local bearer token values.

- **The auth plugin does more than token validation.** It also enforces role lists, validates that path param IDs match token claims (`checkAccountId`, `checkUserId`), resolves partner access, handles API-key fallback, and returns HTTP 426 force-update responses to mobile clients whose version is below the configured minimum. Changes to the plugin affect all of these code paths simultaneously.

- **Custom Go plugins must match the pinned KrakenD and musl toolchain.** Plugins are compiled with `make build-plugins`, which runs the `krakend/builder` Docker image at the version pinned in `KRAKEND_VERSION` (currently `2.10.2`). Updating Go dependencies or changing the Go version requires verifying compatibility with that builder image. CI validates plugins with `make check-plugins-go` and `make check-plugins-krakend`.

- **Adding a `rolesAllowPartner` check inserts an extra backend call.** Any endpoint that sets `auth.rolesAllowPartner` in its settings file will get an automatic preliminary GET to `program-core /v2/programs/interactionpoints` injected by `endpoint.tmpl`. This adds latency and a hard dependency on `program-core` for that route.

- **The dependency list is representative, not exhaustive.** The Makefile `port-forward` target reveals more than 35 downstream services. Any of them can be a gateway dependency; the list in this document covers the most operationally significant ones.

- **Tracking failure does not fail the request, but it is silent by default.** If Kafka is down, the `krakend-check-errors` response plugin logs the error but allows the primary backend response through. Tracking loss goes unnoticed unless you inspect APM or Kafka consumer lag.

## Related Specs and Adjacent Domains

- [Account Service](/internal/account-service)
- [Coupon Service](/internal/coupon-service)
- [Program Service](/internal/program-service)
- [User Service](/internal/user-service)
- [Workflow Service](/internal/workflow-service)
- [Search Service](/internal/search-service)
- [Newsfeed Service](/internal/newsfeed-service)
- [Push Notification Service](/internal/push-notification-service)
- [Reporting Service](/internal/reporting-service)
- [Webhook Service](/internal/webhook-service)
- [Transaction Service](/internal/transaction-service)

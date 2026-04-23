# API Authentication

Convercus API integrations authenticate with OAuth 2.0 through Keycloak. This page explains how technical integrations obtain and refresh access tokens, then use them for API calls.

This page is for backend and system-to-system API access. It does not describe customer login flows or administrator access to the SelfService Portal.

## Environment URLs

Use the API base URL for the environment you are connecting to.

| Environment | API Base URL | Token URL |
| --- | --- | --- |
| Staging | `https://staging.convercus.io` | `https://auth-staging.convercus.io/realms/{program}-staging/protocol/openid-connect/token` |
| Production | `https://api.convercus.io` | `https://auth.convercus.io/realms/{program}/protocol/openid-connect/token` |

`{program}` is the program-specific Keycloak realm identifier. It is usually a short program code and is confirmed by Convercus during project setup.

## Default OAuth Flow

The default integration flow uses `grant_type=password`. Use this when Convercus has configured a machine-to-machine user with username and password credentials.

Required form parameters:

| Parameter | Value |
| --- | --- |
| `grant_type` | `password` |
| `client_id` | `machine-2-machine` |
| `client_secret` | Client secret provided by Convercus |
| `username` | Machine-to-machine username provided by Convercus |
| `password` | Machine-to-machine password provided by Convercus |
| `scope` | `openid` |

## Client Credentials Flow

Some integrations use `grant_type=client_credentials` instead. This is a special machine-to-machine setup and should only be used when Convercus has configured the program for service account authentication.

Calls made with this flow are associated with the service account identity, commonly `service-account-machine-2-machine`.

## Token Usage

Send the returned access token with every API request:

```http
Authorization: Bearer <access_token>
```

The integration guides and API references assume that this bearer token is already available before calling Convercus service endpoints.

## Token Lifetime and Refresh

The token response includes `expires_in`, which is commonly around `1800` seconds, or 30 minutes. Do not hardcode the exact value. Renew access tokens before expiry, for example when around 80% of the returned lifetime has passed.

For `grant_type=password`, refresh the token with `grant_type=refresh_token` and the returned `refresh_token`.

For `grant_type=client_credentials`, a refresh token is not expected. Request a new access token with the same client credentials flow.

## Password Grant Examples

Staging:

```bash
curl --request POST \
  --url 'https://auth-staging.convercus.io/realms/{program}-staging/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'client_id=machine-2-machine' \
  --data-urlencode 'client_secret={clientSecret}' \
  --data-urlencode 'username={username}' \
  --data-urlencode 'password={password}' \
  --data-urlencode 'scope=openid'
```

Production:

```bash
curl --request POST \
  --url 'https://auth.convercus.io/realms/{program}/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'client_id=machine-2-machine' \
  --data-urlencode 'client_secret={clientSecret}' \
  --data-urlencode 'username={username}' \
  --data-urlencode 'password={password}' \
  --data-urlencode 'scope=openid'
```

## Client Credentials Examples

Staging:

```bash
curl --request POST \
  --url 'https://auth-staging.convercus.io/realms/{program}-staging/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=machine-2-machine' \
  --data-urlencode 'client_secret={clientSecret}' \
  --data-urlencode 'scope=openid'
```

Production:

```bash
curl --request POST \
  --url 'https://auth.convercus.io/realms/{program}/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=machine-2-machine' \
  --data-urlencode 'client_secret={clientSecret}' \
  --data-urlencode 'scope=openid'
```

## Refresh Token Examples

Staging:

```bash
curl --request POST \
  --url 'https://auth-staging.convercus.io/realms/{program}-staging/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'client_id=machine-2-machine' \
  --data-urlencode 'client_secret={clientSecret}' \
  --data-urlencode 'refresh_token={refreshToken}' \
  --data-urlencode 'scope=openid'
```

Production:

```bash
curl --request POST \
  --url 'https://auth.convercus.io/realms/{program}/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=refresh_token' \
  --data-urlencode 'client_id=machine-2-machine' \
  --data-urlencode 'client_secret={clientSecret}' \
  --data-urlencode 'refresh_token={refreshToken}' \
  --data-urlencode 'scope=openid'
```

## Token Response

A successful token request returns a JSON response like this:

```json
{
  "access_token": "eyJhbGciOi...",
  "expires_in": 1800,
  "refresh_expires_in": 604799,
  "refresh_token": "eyJhbGciOi...",
  "token_type": "Bearer",
  "scope": "openid profile email"
}
```

| Field | Description |
| --- | --- |
| `access_token` | JWT used for Convercus API calls. |
| `expires_in` | Access token lifetime in seconds. |
| `refresh_token` | Token used to request a new access token when the password grant is used. |
| `refresh_expires_in` | Refresh token lifetime in seconds. |
| `token_type` | Token type to use in the `Authorization` header. |
| `scope` | Scopes and claims included in the token. |

## Legacy Authentication

Some older programs still use the legacy login endpoint instead of OAuth. Use this only when Convercus confirms that your program still uses legacy authentication.

```bash
curl --request POST \
  --url '{apiBaseUrl}/auth/login' \
  --header 'Content-Type: application/json' \
  --data '{
    "org": "{org}",
    "userName": "{userName}",
    "password": "{password}"
  }'
```

| Parameter | Description |
| --- | --- |
| `{apiBaseUrl}` | `https://staging.convercus.io` for staging or `https://api.convercus.io` for production. |
| `{org}` | Organization code provided by Convercus. |
| `{userName}` | API username. |
| `{password}` | API password. |

Legacy tokens expire after about 24 hours. Generate a new token regularly to maintain access.

## Related Pages

- Use [Setup and Configuration](/guides/technical-setup/configuration) for initial environment access and validation.
- Use [Environment and Program Setup](/guides/technical-setup/environment-and-program-setup) for staging and production preparation.
- Use [User Management](/guides/technical-setup/user-management) for administrator access in the SelfService Portal.
- Use [User Service](/guides/usage/capabilities/user-service), [Account Service](/guides/usage/capabilities/account-service), and [Transaction Service](/guides/usage/capabilities/transaction-service) for authenticated API workflows.

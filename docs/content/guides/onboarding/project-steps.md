# Project Onboarding Steps

Use this guide for the phase-by-phase view of a typical Convercus onboarding project. It explains the project sequence, what each phase is meant to achieve, and how Convercus and the client move forward together.

## Timeline

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor': '#00B4D8', 'secondaryColor': '#090685', 'tertiaryColor': '#F72585', 'primaryBorderColor': '#092BFD', 'lineColor': '#092BFD'}}}%%
gantt
title Convercus Onboarding Timeline
dateFormat  X
axisFormat

section Preparation
Contract Signature & Handover :done, sig, 1, 7d
Project Preparation :prep, after sig, 14d

section Alignment
Kickoff :kick, after prep, 1d
Conception :conce, after kick, 21d

section Implementation
Implementation & Configuration :impl, after conce, 60d

section Validation
Acceptance Testing & Training :test, after impl, 28d

section Launch
Go-Live Preparation :prepgo, after test, 14d
Go-Live & Intense Support :live, after prepgo, 28d
```

## 1. Contract Signature and Handover

The onboarding project starts when the agreed scope is handed over from sales into delivery. This establishes the initial assumptions, timeline, and project ownership on both sides.

## 2. Project Preparation

Before kickoff, both sides prepare the baseline information needed to move efficiently. This includes the onboarding questionnaire, initial system landscape details, and alignment on project tools and working routines.

## 3. Kickoff

The kickoff aligns stakeholders on scope, governance, milestones, and working model. By the end of this phase, the project team should understand who owns which decisions and how the project will be run.

## 4. Conception

The conception phase turns the high-level scope into implementation-ready requirements. Workshops define module behavior, integration expectations, and operational flows, while the staging environment is made available for hands-on work.

## 5. Implementation and Configuration

This is where the platform setup and client-side adaptations run in parallel. Convercus configures the agreed modules and rules, while the client adapts connected systems and validates the technical setup.

## 6. Acceptance Testing and Training

The project moves from setup into validation. The client executes the agreed tests, Convercus reviews the results with the project team, and key users receive training for the operational workflows they will own.

## 7. Go-Live Preparation

The focus shifts to launch readiness. Both sides align the cutover plan, remaining dependencies, optional data migration, and the operational timing needed for the live switch.

## 8. Go-Live and Intense Support

The solution moves into production and is closely monitored during the first weeks of live operation. This period is used to stabilize the setup, resolve issues quickly, and confirm that the program is ready to transition into normal operations.

## Dependencies and Notes

- Project duration depends on scope, client-side availability, and external system dependencies.
- Optional modules and integrations usually add workshop and implementation effort.
- The default identity-provider setup uses Convercus, but a client-managed IdP can be integrated when agreed.
- Detailed responsibilities by phase are summarized in [Deliverables Throughout the Project](/guides/onboarding/deliverables).
- Go-live specifics and post-launch support are covered in [Go-Live](/guides/onboarding/go-live) and [Handover to Operations](/guides/onboarding/handover-to-operations).

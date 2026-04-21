# Project / Onboarding Steps

This guide takes you, as a client Project Manager, through every step of the Convercus onboarding journey. Whether this is your first loyalty system or you are replacing an existing one, the following chapters will help you understand what to expect, what your responsibilities are, and how Convercus supports you from contract signature to go-live and beyond. The process is structured, collaborative, and proven to deliver results.

The overall duration of an onboarding project depends on which modules and features you decide to include and on the availability of your team. Throughout the process, Convercus provides a dedicated Project Manager and subject matter experts to guide you.

***

## Summary

After reading this page, you will understand:

* The phased approach and milestones of a Convercus onboarding project.
* How each module (Accounts, Transactions, Coupons, Reporting, Mobile App, Identity Provider, etc.) is implemented.
* What inputs and decisions are required from your team.
* What testing, training, and go-live support look like.
* How Convercus ensures a smooth handover to steady-state operations.

***

## 📅 Onboarding timeline

Below are two alternative visual overviews of the typical Convercus onboarding project. The exact duration depends on scope and client availability.

### Option 1: Gantt-style timeline

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor': '#00B4D8', 'secondaryColor': '#090685', 'tertiaryColor': '#F72585', 'primaryBorderColor': '#092BFD', 'lineColor': '#092BFD'}}%%
gantt
title Convercus Onboarding Timeline
dateFormat  X
axisFormat   

section Preparation
Contract Signature & Handover    :done,    sig, 1, 7d
Project Preparation              :active, prep, after sig, 14d

section Alignment
Kickoff                          :kick, after prep, 1d
Conception (Workshops + Staging Env. + first Training) :conce, after kick, 21d

section Implementation
Implementation & Configuration :impl, after conce, 60d
Client System Adaptations :client, after conce, 60d

section Validation
Acceptance Testing & Training    :test, after impl, 28d

section Launch
Go-Live Preparation              :prepgo, after test, 14d
Go-Live & Intense Support        :live, after prepgo, 28d
```

### Option 2: Horizontal milestone timeline

```mermaid
flowchart TB
    subgraph Convercus
        A[Contract Signature & Handover]
        B[Project Preparation]
        C[Kickoff]
        D[Conception: Workshops + Staging Env. + first Trainings]
        E1[Implementation: Platform Configuration]
        F1[Acceptance Testing: Support & Validation]
        G1[Go-Live Preparation: Cutover Planning]
        H1[Go-Live & Intense Support]
    end

    subgraph Client
        E2[Implementation: Client System Adaptations POS, CRM, Shop]
        F2[Acceptance Testing: Execute Test Cases]
        G2[Go-Live Preparation: Marketing & Vendor Alignment]
    end

    A --> B --> C --> D --> E1 --> F1 --> G1 --> H1
    D --> E2 --> F2 --> G2 --> H1

    classDef phase fill:#00B4D8,stroke:#092BFD,stroke-width:2px,color:#fff;
    class A,B,C,D,E1,F1,G1,H1,E2,F2,G2 phase;
```

***

## 1. Contract signature & handover

The onboarding project begins once the contract is signed. At this milestone, the Convercus Sales team hands over all project details to the Convercus Project Manager. This includes the agreed scope, timelines, and any assumptions made during the sales process.

You, as the client, will assign your own Project Manager at this point. This role is crucial: you will coordinate activities on your side, align with internal stakeholders, and act as the main point of contact for Convercus.

***

## 2. Project preparation

Before the kickoff meeting, preparation ensures both sides are ready to move fast. Convercus provides a questionnaire covering program definition, partner and store structure, interaction points, product groups, and legal requirements such as privacy policies. Your IT team will be asked to provide information about POS, online shop, CRM, and other relevant systems.

During this phase, the scope of included modules is defined. By default, Convercus provides its own Identity Provider, but integration with your own IdP is possible if you prefer.

The preparation concludes with a readiness check: both teams agree on tools for planning, communication, and documentation.

***

## 3. Kickoff

The kickoff meeting marks the official start of the project. Its purpose is to align all parties on goals, scope, responsibilities, and timelines. Together, we review the architecture blueprints, agree on governance and communication routines, and finalize the milestone plan.

At the end of the kickoff, everyone knows their role and the journey ahead.

***

## 4. Conception

The conception phase translates high-level scope into detailed design and configuration requirements. This is where workshops take place, and where the staging environment is delivered so that client and Convercus teams can begin hands-on work.

Workshops are organized for each core module, optional module, and each integration:

* **Accounts & Memberships**: Define account types, membership rules, identifiers, and partner structures.
* **Transactions**: Clarify how POS, online shop, and CRM interact with Convercus. Define earn and burn rules, cancellation handling, and points logic.
* **Coupons**: Define coupon types, assignment rules, validity, and redemption channels.
* **Reporting & KPIs**: Agree on KPI definitions, data transfer requirements, and dashboard setup.
* **Integrations**: Dedicated workshops for cash register systems, online shop platforms, CRM, and email marketing tools. These sessions ensure both technical and business flows are captured.

Convercus provides the staging environment during this phase, pre-configured with standard modules. Delivery also includes training on the SelfService Admin Portal and how to connect to the Convercus API via OAuth, so your team is immediately enabled to start working hands-on.

***

## 5. Implementation & configuration

Following conception, the implementation phase puts decisions into action. Convercus configures the platform, while your teams adapt their systems to integrate smoothly.

### Convercus responsibilities

* Configure modules according to workshop outcomes.
* Set up data models, loyalty rules, and coupon logic.
* Support testing of integrations with staging environment.

### Client responsibilities

* Adapt POS, online shop, CRM, and email marketing systems to interact with Convercus APIs.
* Implement OAuth integration (default Convercus IdP or optional client IdP).
* Execute internal tests to ensure data flows are correct.

By working in parallel, both sides ensure that system integration and platform configuration progress hand in hand.

***

## 6. Acceptance testing & training

Testing ensures that everything works as designed. Convercus provides a detailed test catalog. Your team executes the tests on staging and documents results. Convercus validates technical correctness of the API requests and responses.

At the same time, your operational teams receive training in the Convercus Admin UI: how to search accounts, manage coupons, and resolve customer inquiries. By the end of this phase, your team is ready to operate the program.

***

## 7. Go-Live preparation

In this phase, all systems and people prepare for the switch. Together, we plan the cutover in detail: when to migrate optional historical transaction data, how to align all vendors, and how to monitor the first days of live operation. Marketing materials and launch communications are finalized.

***

## 8. Go-Live & intense support

On the agreed launch date, the program goes live. Convercus provides Intense Support (also called Hypercare) for four weeks. During this time, we monitor KPIs closely, resolve issues quickly, and fine-tune where needed. Typical KPIs include loyalty share of revenue, uplift in average basket size, number of new accounts, and points collected or redeemed.

At the end of Intense Support, the project transitions smoothly into steady-state support.

***

## Notes & dependencies

* Project duration varies with scope and client team availability.
* All modules are available; some are optional. Each optional module adds workshops and may extend the timeline.
* Identity Provider defaults to Convercus, with client IdP as an option.
* Intense Support lasts 4 weeks by default, ensuring a smooth stabilization period.

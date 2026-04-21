# Handover to operations

The Handover marks the formal transition from the Convercus onboarding project into standard operations and long-term support. Once Hypercare concludes, the solution is stable and responsibility shifts from the project organization to the client’s operational teams and Convercus Support. This guide explains what happens during handover, the deliverables provided, and how roles are defined going forward.

***

## Summary

After reading this page, you will know:

* The preconditions required for handover.
* What deliverables Convercus provides to conclude the project.
* The roles and responsibilities after handover.
* How support and escalation are organized going forward.

***

## 1. Preconditions for Handover

**Convercus ensures:**

* 🔵 Solution stability confirmed after Hypercare.
* 🔵 All documentation complete and available.
* 🔵 KPI baseline established (e.g., loyalty share, basket uplift, active accounts).

**Client ensures:**

* 🔴 Operational ownership defined (IT + business).
* 🔴 Key users trained and confident using the Admin Portal.
* 🔴 Escalation paths defined within the client organization.

***

## 2. Handover Deliverables

**Convercus provides:**

* 🔵 Finalized system documentation shared and available.
* 🔵 Admin Portal accounts and configuration handover.
* 🔵 KPI baseline and monitoring setup.
* 🔵 Knowledge transfer sessions with client teams.

**Client provides:**

* 🔴 Acceptance of project closure.
* 🔴 Confirmation of operational readiness.
* 🔴 Named contacts for operations and escalation.

***

## 3. Roles After Handover

A key change during handover is the transition of responsibilities within Convercus: the **Customer Success Manager (CSM)** takes over from the Project Manager as your main point of contact. This ensures continuity and a long-term focus on your success beyond the initial implementation.

**Client owns:**

* 🔴 Daily business operations (account management, campaigns, customer service).
* 🔴 First-line support for internal users.
* 🔴 Monitoring KPIs against baseline.

**Convercus owns:**

* 🔵 Customer Success Manager as primary ongoing contact.
* 🔵 2nd and 3rd line support.
* 🔵 Technical platform maintenance and updates.
* 🔵 Incident resolution and bug fixing.

***

## 4. Support and Escalation Model

After handover, the project transitions to the Convercus **Support Model**:

* 🔵 Tickets are logged via the Convercus Support Portal.
* 🔵 Convercus provides 2nd/3rd line support according to SLA.
* 🔴 Client provides first-line support and escalates issues as needed.
* 🔴 Escalations within client org go via the Client Project Manager → Executive Sponsor.
* 🔵 Escalations within Convercus go via the Customer Success Manager → Head of Delivery.

***

## 📊 Handover Checklist

| Area               | Convercus Responsibilities                                                            | Client Responsibilities                 |
| ------------------ | ------------------------------------------------------------------------------------- | --------------------------------------- |
| Stability          | 🔵 Confirm solution stable after Hypercare                                            | 🔴 Confirm system ready for operations  |
| Documentation      | 🔵 Provide finalized Confluence documentation, KPI baseline                           | 🔴 Review and acknowledge documentation |
| Knowledge Transfer | 🔵 Conduct knowledge transfer, Admin Portal access handover                           | 🔴 Ensure trained key users             |
| Escalation Paths   | 🔵 Define Convercus escalation contacts                                               | 🔴 Define client escalation contacts    |
| Closure            | 🔵 Mark project formally closed and introduce Customer Success Manager as new contact | 🔴 Approve project closure              |

***

## 🎯 Visual Flow: From Project to Operations

```mermaid
flowchart LR
    A[Project Phase] --> B[Go-Live]
    B --> C[Hypercare]
    C --> D[Handover]
    D --> E[Ongoing Support]

    subgraph Convercus
        PM[Project Manager]
        CSM[Customer Success Manager]
    end

    PM -.-> D
    D --> CSM

    classDef conv fill:#00B4D8,stroke:#092BFD,stroke-width:2px,color:#fff;
    classDef client fill:#F72585,stroke:#092BFD,stroke-width:2px,color:#fff;

    class A,B,C,PM conv;
    class D,E,CSM client;
```

***

## Notes

* Handover marks the **end of the project phase** and the start of operational responsibility.
* The client team takes ownership of day-to-day operations, supported by Convercus through defined support tiers.
* After handover, the **Customer Success Manager (CSM)** becomes the primary point of contact for all ongoing topics.
* Confluence remains the **single source of truth** for project documentation and system knowledge.
* A separate **Continuous Improvement** guide explains how KPIs are monitored and optimized after handover.

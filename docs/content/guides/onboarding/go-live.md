# Go-Live

Use this page for the launch-specific part of the onboarding journey: what needs to be ready before launch, what happens during the switch to production, and how the first live weeks are supported.

## Preconditions

Before go-live, the project should have:

- an agreed cutover plan
- confirmed readiness of the connected client systems
- a clear launch date and operational coordination model
- monitoring and support contacts in place

## Go-Live Execution

On the launch day, Convercus and the client work through the cutover plan together:

- Convercus activates the agreed production setup and monitors the platform
- the client confirms readiness on connected systems and business operations
- both sides stay in close contact to react quickly if issues appear

## Hypercare

The first weeks after launch are handled as an intensified support period:

- Convercus monitors the live setup closely and coordinates issue handling
- the client provides operational feedback and escalates anything blocking stable live use
- both sides use the period to stabilize the solution before standard operations take over

## Go-Live Checklist

| Area | Convercus | Client |
| --- | --- | --- |
| Cutover plan | Prepare and coordinate the launch plan | Review and approve the plan |
| Technical readiness | Confirm platform readiness and monitoring | Confirm connected-system readiness |
| Launch coordination | Align timing and support coverage | Align business launch activities |
| Hypercare | Provide intensified support and follow-up | Provide feedback and escalation input |

## Timeline

```mermaid
gantt
title Go-Live and Hypercare Timeline
dateFormat D
tickInterval 7day

section Readiness
Cutover Plan and Checklist Completed :done, a1, 0, 1w
Client Approval and Launch Readiness :done, b1, 0, 1w

section Go-Live
System Activation and Monitoring :a2, after a1, 1d
Client Launch Activities :b2, after b1, 1d

section Hypercare
Monitoring and Support :a3, after a2, 4w
Feedback and Escalations :b3, after b2, 4w
```

## Notes

- Go-live should only happen once the agreed readiness criteria are met.
- Hypercare is meant to stabilize the live setup, not to replace missing project preparation.
- Ongoing ownership after hypercare is described in [Handover to Operations](/guides/onboarding/handover-to-operations).

# Exec: the executive beneath the Agent

[Architecture](Overview.md)

Exec is TesseractUI's domain-neutral execution substrate. Its purpose is to make scheduling, waiting, communication and resource ownership real mechanisms outside inference.

A task is a schedulable unit of work, not a new durable AI identity. The Agent Runtime can retain its working identity while a task waits, completes, fails or is replaced.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Running: dispatch
    Running --> Waiting: wait for event
    Waiting --> Ready: signal / completion
    Running --> Finished: completion
    Finished --> [*]
```

*Simplified task lifecycle; cancellation and failure paths are omitted from this illustration.*

Exec provides task identities, READY/RUN/WAIT mechanics, clocks, signals, typed message ports, dispatch tickets, resource reservations and leases, and cancellation contracts. Work and completions are correlated with their owning lifecycle so an obsolete task cannot silently act as the current one.

Exec does not interpret the meaning of a user's message, a Skill, an Avatar, a provider's native session or a Team work item. Those responsibilities belong to the relevant domain runtimes and Host. Exec receives generic execution demands and applies its own mechanical rules.

This distinction prevents each new capability from creating a second scheduler. A future Team Lead may decide how to decompose a project, but the underlying mechanics of scheduling and messaging remain shared.

**Status:** implemented foundation. Product workflows using the substrate are at different stages of integration; the presence of an execution mechanism does not establish that every proposed feature is operational.

## Current development build

Actual pre-alpha interface screenshots. Select an image for the original resolution. These illustrate the interface, not complete feature qualification.

**Runtime logs** — Filterable runtime events and connection diagnostics for troubleshooting.

[![Logs screen with event severity, subsystem, provider and diagnostic details](../assets/TesseractUI_Logs.png)](../assets/TesseractUI_Logs.png)


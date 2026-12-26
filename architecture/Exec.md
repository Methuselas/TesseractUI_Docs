# Exec: the executive beneath the Agent

[Architecture](Overview.md) · [Components](components/Overview.md)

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

This distinction prevents each new capability from creating a second scheduler. A [Team](Teams.md) Lead may decide how to divide a project, but the underlying mechanics of scheduling and messaging remain shared.

## What this gives you

- **Waiting costs nothing.** An Agent waiting for a build or for your approval is not generating tokens to pass the time.
- **Stop means stop.** Cancellation follows the work down to the running operation.
- **Two models can share one GPU.** Memory is claimed before it is used, so work queues for it and does not collide.
- **Late answers stay late.** The result of a cancelled task cannot overwrite the current one.

Exec also keeps the catalogue through which [Libraries](components/Libraries.md) are opened, and the Assigns that give locations stable names.

**Status:** implemented. Chats, background commands, Local models and [Teams](Teams.md) all run on it.

## Current development build

[![Logs screen with event severity, subsystem and diagnostic details](../assets/screens/logs.webp)](../assets/screens/logs.webp)

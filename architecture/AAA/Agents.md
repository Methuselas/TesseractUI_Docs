# Agents: continuity of work

[AAA overview](Overview.md) · [Exec](../Exec.md)

> The Agent is the application. The model is the engine of thought.

An Agent is a durable application/work identity above the scheduler. It owns working configuration and associated lifecycle state, including its environment, capability and permission references, mailbox metadata and wake policy. Its default Engine profile is an inference binding, not its identity.

An Agent can continue to exist while no model is resident, while work waits on an event, or while a provider is unavailable. Tasks and worker sessions can be replaced without making them the durable owner of work.

This architecture avoids creating a new persistent Agent for every narrow task. Much specialization can instead belong to Models and Skills; a future Archetype can describe a reusable role.

## Operational authority

A user grants capabilities through authoritative configuration. The Host enforces the resulting scope and permissions at the appropriate operation boundary. Agent instructions and the model's generated arguments are not substitutes for these checks.

## Example

A Development Workspace Agent might have a configured project environment, a default local model and appropriate permissions. A separate Agent might provide a different working environment. Neither needs an Avatar to be productive. Future Cast selection would let users add personal identity and role guidance independently of the working environment.

**Status:** durable Agent and conversation lifecycle foundations exist. AAA casting and broader Agent orchestration remain incomplete. Changing providers must respect actual session and capability contracts.

# Teams: durable collaborative workspaces

[Architecture](Overview.md) · [Exec](Exec.md) · [Archetypes](AAA/Archetypes.md)

Teams are intended to extend TesseractUI from individual Agent workflows into collaborative AI workspaces. A Team is not simply a list of durable specialist Agents chatting to each other. It is a persistent work environment with model-backed workers, responsibilities and recoverable progress.

```mermaid
flowchart TD
    T[Team workspace] --> L[Team Lead role]
    T --> W1[Worker / model configuration]
    T --> W2[Worker / model configuration]
    T --> D[Durable work items and checkpoints]
    T --> M[Messages and handoffs]
    E[Exec mechanics] --- L
    E --- W1
    E --- W2
```

A Team Lead would provide semantic planning and direction. Exec would provide the actual scheduling, messages, waits and resource arbitration. The Team layer must not establish another scheduler or independently grant execution authority.

A worker's session is replaceable; its completed and recorded work should not disappear merely because that worker runs out of context or becomes unavailable. Archetypes may eventually help express professional roles, while Skills and Models supply appropriate competence and intelligence.

**Status:** Teams is currently a development skeleton, not an operational feature. Team coordination semantics, permissions, lifecycle and user workflows still require implementation and qualification. The diagram is a target concept only.

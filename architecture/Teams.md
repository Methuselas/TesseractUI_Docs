# Teams: durable collaborative workspaces

[Architecture](Overview.md) · [Exec](Exec.md) · [Archetypes](AAA/Archetypes.md)

A Team is a place where several Agents work on one goal and the work outlives any of their sessions. It has members, a plan, a shared folder, messages and a history.

A group of models that chat with each other can *talk* about finishing a task. In a Team, a task is a record with an owner, a state and a result.

```mermaid
flowchart TD
    O[You] --> T[Team]
    T --> LD[Lead]
    T --> M1[Member<br/>Agent · Model · Archetype]
    T --> M2[Member<br/>Agent · Model · Archetype]
    T --> W[Work items]
    T --> R[Group Chat]
    LD -->|plans and assigns| W
    M1 -->|claim, work, report| W
    M2 -->|claim, work, report| W
```

## Members

Each member has a place in the Team, with an Agent, a Model and, if you like, an [Archetype](AAA/Archetypes.md) of its own. The same Agent can hold several places: one Local coding Agent could be both Software Engineering and Code Reviewer, with a separate conversation for each. Removed members can come back.

The **Lead** plans and hands out work. The Lead can be a member, or you.

## Work

- **Work items** have dependencies, an owner, a state and a result, shown as a board, a list and a burndown.
- **A new assignment starts clean.** The member begins with the assignment rather than with everything it did before. The full history is kept.
- **Failure is recorded, not hidden.** A failed item keeps its reason and can be run again. The Lead can retry it up to three times; you can always do so.
- **Suspend** lets running work finish and starts nothing new.
- **Restarts are survivable.** Closing the application does not throw away the Team's plan or its open work.
- **No progress means stop.** A Team that keeps going without getting anywhere is halted for your attention.

[![Team task board with one item running and three finished](../assets/screens/team-tasks.webp)](../assets/screens/team-tasks.webp)

## The plan

The Team Lead can keep a plan. It names a destination and records the decisions on the way to it. Each decision shows whether it can be made now, waits for another one, or is yours to make. A decision starts no work by itself.

[![Team plan with a destination and four decisions, one decided and one for the Owner](../assets/screens/team-plan.webp)](../assets/screens/team-plan.webp)

## The Steward

The Steward is software, not another Agent. It keeps the bookkeeping that would otherwise use the Lead's attention and context: which items returned, which are waiting to be checked and what is queued. It calls no model and schedules nothing.

## Group Chat

The Team has a room in which you and all the members can talk. Each member takes its turn and sees what the others have said.

Group Chat works, but it is slow with Local models: members answer one at a time, and a different model may have to load for each answer. It has not been fully tested with every combination of models yet.

[![Group Chat in which two members on different Local models answer the same question](../assets/screens/team-group-chat.webp)](../assets/screens/team-group-chat.webp)

Member chats can be laid side by side or in a grid.

## One graphics card, several models

On a normal PC, two Local models often do not fit in graphics memory together. TesseractUI plans for that:

- a member whose Model does not fit yet **waits for the GPU** instead of failing;
- a member that is waiting for an approval in Group Chat **steps out**: its state is set aside and its Model is unloaded, so that someone else can work.

A Team of Local models can therefore take turns on one card. It is slower than running them side by side, but it works.

## On the phone

A Team is one row in the sidebar and opens in its own window, also in the [phone view](../guides/Phone-Access.md).

## Who decides what

The Lead gives direction, and [Exec](Exec.md) does the scheduling. A Team is not a second scheduler and gives nobody new permissions. Each member keeps its own Agent's access level.

**Status:** implemented in development builds, including planning, Group Chat, failure recovery and GPU sharing. A large set of fixes was integrated in late December 2026; live verification and acceptance of the complete feature are still pending.

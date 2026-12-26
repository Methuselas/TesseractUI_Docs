# AAA: Agent, Avatar and Archetype

[Home](../../README.md) · [Architecture](../Overview.md)

AAA separates three things that AI applications usually mix together: **the work**, **the self** and **the role**. The model supplies the intelligence, but it owns none of them.

| Component | Question it answers | State |
| --- | --- | --- |
| [Agent](Agents.md) | What working environment and permissions are in use? | Implemented |
| [Archetype](Archetypes.md) | What job is being done, and to what standard? | Implemented as guidance; Archetype Memory is design |
| [Avatar](Avatars.md) | Who is the AI? | Design |
| Model | What intelligence is available? | [Implemented](../inference/Model-Runtime.md) |
| Skill | What know-how applies? | [First version implemented](../components/Skills.md) |

```mermaid
flowchart TD
    C[Conversation] --> A[Agent<br/>work and authority]
    C --> R[Archetype, optional<br/>role and standards]
    C -.-> V[Avatar, planned<br/>personal continuity]
    C --> M[Model<br/>intelligence]
    S[Skills] -.->|when relevant| C
```

## What you can do today

Take one development Agent with its folder, instructions and access level. Give it the *Software Engineering* Archetype in one chat and *Code Reviewer* in another. In a [Team](../Teams.md), give two members the same Agent and different Archetypes. Change the Agent's Model, and its folder, instructions, history and role stay as they are.

## The rule that holds it together

Only the Agent's settings and the Host decide what may happen. An Archetype called "Development Lead" has no more access than one called "Tutor". An Avatar will have none either. Provider credentials belong to the Model's profile, never to a personality or a role.

## Still ahead

Avatars, Archetype Memory and the full [conversation Cast](Conversation-Cast.md), in which you choose all of these when you start a chat, remain design work. They depend on the [Memory](../context/Memory.md) design.

**Status:** Agents and Archetype guidance are implemented in development builds. Avatars, identity Memory and the full Cast are not.

# AAA: Agent, Avatar and Archetype

[Architecture](../Overview.md) · [Home](../../README.md)

AAA is TesseractUI's planned architecture for separating operational identity, personal identity and professional responsibility. The model supplies intelligence; it does not own these identities.

| Component | Question it answers |
| --- | --- |
| [Agent](Agents.md) | What working environment and authority are being used? |
| [Avatar](Avatars.md) | Who is the AI intended to be? |
| [Archetype](Archetypes.md) | What role and standards guide the work? |
| Engine / Model | What inference capabilities are available? |
| Skill | What reusable competence is relevant? |

## The conversation Cast

The proposed Cast identifies the components selected for a conversation. The Agent is required; Avatar and Archetype are optional. The Engine profile and model selection establish the inference binding. Skills may be discovered and selected when relevant; they are not additional identities in the Cast.

```mermaid
flowchart TD
    C[Conversation Cast] --> A[Agent: work and authority]
    C --> V[Optional Avatar: personal continuity]
    C --> R[Optional Archetype: role and standards]
    C --> M[Engine profile / model: inference]
```

An illustrative software-development Cast might combine a Development Workspace Agent, a familiar Avatar, the Development Lead Archetype and a capable reasoning model. A different conversation could use the same working environment with an Engineer Archetype and a local coding model. The identities remain conceptually distinct even when their use overlaps.

The Agent and Host retain operational authority. Neither personal identity nor professional responsibility conveys a grant. Provider credentials belong to the Engine profile, not to an Avatar or Archetype. Provider-native permission settings cannot be assumed to translate across Engines.

The design distinguishes continuity across conversations and Engines from migration of an existing native provider session. It does not promise unrestricted in-flight model switching. Some Avatar sharing, concurrency and Memory questions remain for future design resolution.

[More about conversation casting](Conversation-Cast.md)

**Status:** AAA is target architecture. Existing Agents and inference profiles provide foundations; complete conversation casting, Avatars, Archetypes and their Memory integration are not implemented product features.

# Conversation Cast

[AAA overview](Overview.md)

The proposed conversation Cast assembles independent identity and inference components for a conversation.

| Selection | Purpose |
| --- | --- |
| Agent | Working identity, environment and authority |
| Avatar (optional) | Personal identity |
| Archetype (optional) | Role guidance and standards |
| Engine profile | Backend binding, credentials and provider-specific configuration |
| Model | Inference selection where supported |

In the design input, the Cast is established when the conversation is created. Native provider sessions remain associated with their Engine; arbitrary in-flight Engine migration is not part of the initial design. Continuity across conversations is a matter of durable authorized history, guidance and future scoped Memory.

A conceptual creation screen could offer the Agent, optional Avatar and Archetype, and discovered Engine/model choices. Backend-specific capabilities and permission vocabularies must remain distinct. Presentation requests these selections; the Host validates the resulting binding.

None is a meaningful selection for Avatar and Archetype. A user should not have to configure an artificial personality to use an Agent for practical work.

**Status:** target design, not a current setup guide. Final casting and Memory implementation remain to be qualified.

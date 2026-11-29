# Unified Memory

[Architecture](Overview.md) · [AAA](AAA/Overview.md) · [VCM](Virtual-Context-Management.md)

Conversation history and semantic Memory are related but different. History records what happened. Memory is intended to retain knowledge and experience useful beyond an individual conversation.

The design direction is one Memory subsystem with typed ownership and scope, not a separate database product for every kind of intelligence. Different owners can have different eligibility and continuity requirements while relying on common persistence and retrieval mechanisms.

| Intended domain | Purpose |
| --- | --- |
| Avatar | Individual experiences, identity continuity and relationship knowledge |
| Archetype | Generalized role-specific lessons |
| Skillset | Competence history associated with a Skill |
| Project | Relevant project knowledge and decisions |
| Agent, Team and task | Work-related knowledge where the final design requires it |

Owner and scope are separate concepts. Sharing a model or using the same Archetype must not automatically make one conversation's private information eligible in another. Engine/model provenance identifies how a record was formed, not who owns it.

## Retrieval and context

Memory is intended to stay outside active model context until relevant and authorized. The Context Runtime decides what enters the working projection; a retrieval provider does not grant access by returning a candidate. Stored knowledge can be inspected, corrected or deleted under appropriate lifecycle rules.

The intended Memory Commodity has a global control. When disabled, capture and recall should stop, including in-flight delivery, without destroying the stored records. Owner inspection and management remain distinct from model-facing use.

## What remains undecided

The detailed Memory record schema, retrieval implementation, consolidation, admission and cross-domain transfer mechanisms require further architectural reconciliation and approval. The project does not currently claim a working universal long-term memory engine or automatic cross-model learning. VCM's exact-history retrieval and summaries should not be confused with that future Memory system.

**Status:** planned/deferred. Prior designs inform the identity and ownership requirements, but are not authorization for a specific storage backend or production implementation.

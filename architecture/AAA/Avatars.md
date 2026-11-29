# Avatars: continuity of self

[AAA overview](Overview.md) · [Memory](../Memory.md)

An Avatar is intended to represent personal identity independently of the Agent and inference model.

The planned system separates three concepts:

| Concept | Meaning |
| --- | --- |
| Avatar Runtime | Shared machinery that makes Avatar identity and continuity possible |
| Avatar Persona | Authored, versioned starting identity |
| Avatar Instance | One individual continuity derived from a Persona |

```mermaid
flowchart TD
    P[Authored Persona] --> A[Avatar Instance A]
    P --> B[Avatar Instance B]
    A --> AM[Own experiences and eligible Memory]
    B --> BM[Own experiences and eligible Memory]
```

Two Instances of the same Persona can share an authored origin without sharing their subsequent experiences. A new model need not be treated as a new personal identity. The intended continuity is supported by durable identity records, guidance and appropriately scoped Memory, not by claiming that a particular model's weights embody a unique person.

Blu is the project's reference Persona for the planned Avatar Runtime. Blu is not the Runtime itself, and custom Personas are not intended to inherit Blu's personality.

The Avatar is not an operational authority. It does not own provider credentials or grant Tools permission. The planned design distinguishes original Persona provenance from individual continuity and growth, while preserving the applicable safety and authorization boundaries.

**Status:** deferred architecture. The precise Memory implementation, continuity mechanisms and associated qualification are not yet approved for production implementation. This is a design direction, not a claim of model consciousness or an available feature.

# Runtime architecture

[Home](../README.md) · [Amiga inspiration](Amiga-Inspiration.md)

> If correctness depends on a mechanism existing, implement the mechanism outside the model rather than relying on prose simulation.

TesseractUI is a local-first durable Agent application/runtime. Models provide semantic reasoning; the Host provides the mechanical environment in which that reasoning takes place. The following describes architectural responsibility, not a claim that every subsystem is complete.

```mermaid
flowchart TD
    U[User] --> W[Workbench / presentation]
    W --> S[Server adapter / API]
    S --> A[Agent Runtime / Host]
    S --> E[Exec]
    A <--> E
    A --> C[Context Runtime]
    A --> M[Model Runtime]
    A --> T[Tool Commodity]
    A --> SK[Skill Commodity]
    C --> V[VCM]
    C --> H[Authorized exact history]
    M --> D[Inference Devices]
    D --> L[Local inference]
    D --> R[Remote inference]
    T --> B[Libraries]
    SK --> P[Skill packages]
    B --> F[DataTypes / external Devices as required]
```

*Conceptual view of selected relationships. Arrows indicate cooperation, not a crate dependency graph or a transfer of authority. Future AAA, Memory and Teams extend this environment.*

## Responsibilities

| Component | Owns or provides |
| --- | --- |
| Workbench | Presentation and user interaction, not runtime authority |
| Server adapter | Authenticated application requests, APIs and realtime events |
| Host and Agent Runtime | Domain lifecycle, Agent state, configuration, authorization and work continuity |
| [Exec](Exec.md) | Domain-neutral execution mechanics, scheduling, signals, messages and resource leases |
| [Model Runtime](Model-Runtime.md) | Model/backend capabilities, binding, resource needs and residency |
| [Context Runtime and VCM](Virtual-Context-Management.md) | Bounded working-context projection and historical retrieval support |
| Libraries | Reusable, versioned callable implementations |
| Devices | Specialized I/O and backend boundaries |
| Resources | Ownership and arbitration of scarce or exclusive capacity |
| Commodities | Named utility domains with defined inputs, outputs and limits |
| Assigns and handlers | Stable logical names and endpoint behavior independent of physical locations |
| [DataTypes](DataTypes.md) | Shared artifact recognition and processing, distinct from Libraries |
| [Skills](Skills.md) | Reusable procedural knowledge and competence |

A Commodity defines a utility domain. It does not implement operations, authorize requests, own its own process or establish another scheduler. Libraries implement operations; Devices reach external systems; the Host and Exec manage authorized execution.

## A conceptual turn

1. The user submits a request within an Agent's working environment.
2. The Host validates the request, lifecycle state and applicable permissions.
3. Context Runtime assembles a bounded working projection from eligible sources. VCM can help preserve useful continuity.
4. The selected Engine/Model performs inference through its Device.
5. If the model requests a Tesseract Tool, the Host checks the operation and target, the Tool Commodity resolves it, and the relevant Library or Device performs the work through existing runtime mechanisms.
6. A correlated result is returned and durable history is maintained according to the conversation's lifecycle.

The exact request sequence and supported capabilities vary by provider. The model cannot grant itself permissions through generated text. Presentation cannot confer authority. A cached result or a successful earlier operation is not a new authorization.

## Design laws

Exact sources outrank lossy derivatives. Retrieval discovers candidates; Context Runtime decides admission. Caches are disposable. Available packages are not automatically resident in model context. Backend capabilities must be represented honestly. Work must have one authoritative lifecycle owner, and completion must be checked against the current generation so stale work cannot commit.

## Technology

Rust implements the runtime, storage and backend infrastructure. SQLite provides durable local application storage. Svelte 5, Bits UI and Tauri underpin the desktop presentation. Local inference includes llama.cpp/llama-swap integration. These technologies serve the architecture rather than define its domain authority.

## Status

Working runtime and desktop foundations exist. The integrated product is pre-alpha. The [roadmap](../ROADMAP.md) separates current development from future capability goals.

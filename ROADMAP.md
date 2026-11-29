# Development roadmap

[Project overview](README.md) · [Architecture](architecture/Overview.md)

**Current stage: development, before public Alpha.** This roadmap describes priorities and release criteria, not a dated release schedule or a promise of particular features on a particular day.

## Current work

Virtual Context Management is being developed and qualified for reliable Local operation, bounded historical retrieval, adaptive resources and structural scalability. Conversation Trash and permanent purge are being developed in an isolated workstream; integration follows VCM acceptance. Reversible conversation deletion already has a backend foundation, but the complete user-facing recycle-bin lifecycle is not yet available.

## Before the first public Alpha

| Area | Required outcome |
| --- | --- |
| VCM | Integrated, reliable context management and authorized historical retrieval |
| Trash | Recoverable deletion, manual and automatic permanent purge after 30 days, safe storage maintenance and recovery backup |
| Tools | Solid, usable tool execution and permission handling |
| Skills | Reliable discovery, selection and use of reusable competence |
| DataTypes | Reliable artifact recognition, processing and delivery to supported models |
| Model tuning | Usable controls reflecting each model and backend's real capabilities |
| Settings | Coherent organization, sensible defaults and reliable persistence |
| Inference server configuration | Reliable external server configuration at minimum; managed llama-server is the preferred default experience |
| Integrated usability | Ordinary setup and usage work without developer intervention |

Trash is the first integration priority following VCM. Tools, Skills, DataTypes and the remaining usability work follow the established priorities. The Alpha is an acceptance boundary, not a label for an internal checkpoint.

## Longer-term direction

AAA conversation casting, persistent Avatar identities, Archetypes, unified Memory and functional Teams are important design goals. They are not announced as first-Alpha features. Broader provider integration, remote/mobile experience, deeper artifact support and hardware-specific optimization will be evaluated as the foundation matures.

## How progress is communicated

Development is tracked in the engineering repository. This public roadmap changes when product priorities or readiness materially change, rather than with every implementation checkpoint. The public changelog will describe actual public releases when they occur.

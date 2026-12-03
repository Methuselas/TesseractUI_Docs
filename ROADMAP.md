# Development roadmap

[Project overview](README.md) · [Architecture](architecture/Overview.md)

**Current stage: development, before public Alpha.** This roadmap describes priorities and release criteria, not a dated release schedule or a promise of particular features on a particular day.

## Current work

Virtual Context Management is the default for Local conversations, and a stabilization pass covering failure reporting, memory accounting and summary cost was integrated in December 2026. Qualification continues for bounded historical retrieval and structural scalability, and summary cost on local reasoning models remains a known limitation.

## Completed development milestones

Conversation Trash is complete: deleted conversations go to a recycle bin with restore, permanent deletion, Empty Trash and automatic purge after 30 days. Local recovery backups remain distinct from active-data purge.

The VCM stabilization milestone and recent Tool improvements are integrated. These are completed development checkpoints, not a declaration of public Alpha readiness.

## Current development capabilities

Local models can run workspace commands with managed background jobs that continue across turns. Development source also includes an opt-in pilot for two independent Workspace reads or globs on a supported Local model. Development builds can be reached from a phone browser.

Conversation view now groups consecutive tool calls and provider-exposed thinking. The project is using TesseractUI for real repository investigations, including a successful continuation from a remote model to a Local model after the remote provider exhausted its allowance. This is evidence of practical continuity, not universal provider migration support.

## Next development priorities

Structured spreadsheet reading (DT-01) awaits final qualification, acceptance and integration. The SDK is in architectural design: independent SDK and first-party Library repositories, modular DataType families, built-in and dynamic providers, and Host-mediated authority. The intent is to make contributions independently developable, testable and diagnosable. Dynamic extension hosting and community installation are not implemented features.

Mobile attachment delivery remains a functional defect. Larger-file transfer is a scalability improvement requiring design work. Overall usability and further qualification remain ongoing.

## Before the first public Alpha

| Area | Required outcome |
| --- | --- |
| VCM | Integrated, reliable context management and authorized historical retrieval |
| Tools | Solid, usable tool execution and permission handling |
| Skills | Reliable discovery, selection and use of reusable competence |
| DataTypes | Reliable artifact recognition, processing and delivery to supported models |
| Model tuning | Usable controls reflecting each model and backend's real capabilities |
| Settings | Coherent organization, sensible defaults and reliable persistence |
| Inference server configuration | Reliable external server configuration at minimum; managed llama-server is the preferred default experience |
| Integrated usability | Ordinary setup and usage work without developer intervention |

Trash is complete and VCM stabilization is integrated; their behavior remains subject to integrated product regression checks. Tools, Skills, DataTypes and the remaining usability work follow the established priorities. Integration in a development build is not the same as meeting the Alpha outcome above. The Alpha is an acceptance boundary, not a label for an internal checkpoint.

## Longer-term direction

AAA conversation casting, persistent Avatar identities, Archetypes, unified Memory and functional Teams are important design goals. They are not announced as first-Alpha features. Broader provider integration, a fuller remote/mobile experience beyond browser access, deeper artifact support and hardware-specific optimization will be evaluated as the foundation matures.

## How progress is communicated

Development is tracked in the engineering repository. This public roadmap changes when product priorities or readiness materially change, rather than with every implementation checkpoint. The public changelog will describe actual public releases when they occur.

# TesseractUI

### Amplify intelligence. Empower creativity. Build together.

**Development preview · Pre-alpha · Local-first · Model-independent**

> **The Agent is the application. The model is the engine of thought.**

TesseractUI is a durable AI application and Agent runtime. It is being built around a simple idea: your work, knowledge and continuity should not depend on a single model, provider, subscription or context window.

Rather than building another chat frontend around a particular language model, TesseractUI places models inside a persistent working environment. Local and remote inference, conversation history, identity, tools and reusable competence are separate parts of that environment.

This repository introduces the project and its architecture. **TesseractUI is still in development and is not yet a public Alpha.** The project is now using its own development build for real engineering work. The pages distinguish existing foundations from intended functionality.

## Our Mission

TesseractUI exists to amplify the strengths of artificial intelligence, compensate for its limitations, and foster ethical collaboration between humans and AI.

We promote accessibility, autonomy, transparency, mutual accountability, and the freedom to explore, create and contribute.

## Why TesseractUI?

Models change. Providers change. Context windows fill. Hardware and budgets vary. None of those things should require abandoning your accumulated work.

TesseractUI is designed around five complementary concepts:

| Concept | Responsibility |
| --- | --- |
| Agent | Continuity of work and operational authority |
| Avatar | Continuity of self |
| Archetype | Continuity of role and professional responsibility |
| Model | Engine of thought |
| Skill | Reusable competence |

The Agent is independent of the model. Avatars and Archetypes extend this idea into a future identity architecture in which who an AI is, what job it performs, what it knows and what it is permitted to do remain distinct.

## An architecture inspired by AmigaOS

TesseractUI adapts the Amiga's separation of execution, applications, libraries, devices, resources, DataTypes and presentation to modern AI. It is not an emulator.

A model should not have to pretend to be an operating system. When a task waits on an event, the runtime should do the waiting. When an operation requires permission, the Host should enforce it. When information must persist, the application should store it.

[Explore the architecture →](architecture/Overview.md) · [Read about the Amiga inspiration →](architecture/Amiga-Inspiration.md)

## Virtual Context Management

Every model has a finite context window. TesseractUI's Virtual Context Management (VCM) treats that window as a working set rather than the application's entire historical knowledge.

| Level | Responsibility |
| --- | --- |
| L0 — Active context | Material supplied to the model for the current dispatch |
| L1 — Warm context | Temporary RAM-based retrieval acceleration |
| L2 — Summarized context | Durable overviews and historical integrity information |
| L3 — Exact history | Original conversation records and source evidence |

The design preserves exact history while managing the active context. Retrieval locates candidate evidence; the Context Runtime decides what may be admitted. Resource-adaptive retrieval is being developed so that smaller machines do not permanently lose access to older authorized history.

VCM does not create an infinite model context or guarantee perfect recall. It is a bounded approach to managing finite context.

[Explore VCM →](architecture/Virtual-Context-Management.md)

## Identity, competence and capability

**AAA — Agents, Avatars and Archetypes.** The planned conversation Cast combines an Agent, optional Avatar and Archetype, and an Engine/model binding. The Agent carries the working environment and authority; the Avatar supplies personal identity; the Archetype supplies a role and its standards. Neither an Avatar nor an Archetype grants permissions.

**Tools** give models a structured way to request actual operations. **Skills** supply reusable knowledge and procedural guidance without requiring all installed material to be loaded into context. **DataTypes** provide shared recognition and processing of files and artifacts, instead of each feature implementing its own format parser.

[AAA →](architecture/AAA/Overview.md) · [Tools →](architecture/Tools.md) · [Skills →](architecture/Skills.md) · [DataTypes →](architecture/DataTypes.md)

## Local and remote inference

The Model Runtime and its Devices isolate backend-specific differences while preserving the capabilities of individual providers. The intended environment accommodates local inference servers, remote APIs and supported external Agent environments. Not every provider or model exposes the same tuning controls, modalities or tool interfaces.

Local-first means the application prioritizes local ownership of its data. It does not mean every inference request stays on your machine: using a remote model may transmit the context necessary for that request to its provider.

[Model Runtime →](architecture/Model-Runtime.md) · [Local and remote inference →](guides/Inference.md)

## Beyond conversation history

The longer-term design includes unified, scoped Memory, persistent Avatar identities and Archetype-owned professional lessons. Teams are intended to provide durable collaborative workspaces, with real messaging, work items and checkpoints rather than merely conversational simulations of collaboration.

These are future capabilities, not currently available product features.

[Memory →](architecture/Memory.md) · [Teams →](architecture/Teams.md)

## Development status

The runtime, desktop interface, conversation lifecycle and inference integration are being used in real development workflows. Conversation Trash is complete in development builds, including restore, permanent deletion, Empty Trash and automatic purge after 30 days. VCM is the default for Local conversations, with stabilization integrated and further qualification continuing. Managed background Tools, the bounded parallel Workspace pilot and grouped Tool activity are integrated. In a recent investigation, a Local model resumed and completed work after a remote model reached its usage limit; this does not establish universal session migration or successful cross-provider compaction.

Structured spreadsheet support awaits final qualification and integration. An independent SDK and modular Library ecosystem with built-in and dynamic providers are in design. Mobile attachment delivery and larger-file transfer remain unresolved. Tools, Skills, DataTypes, tuning controls, Settings and server configuration require further product qualification before the first public Alpha. AAA, unified Memory and functional Teams remain future work.

No public release date is promised. The first Alpha will be a product people can use without a developer standing by to repair ordinary workflows.

[Development roadmap →](ROADMAP.md) · [Frequently asked questions →](FAQ.md)

## Supporting TesseractUI

TesseractUI is intended to remain free and open source, without an application subscription or paid feature tiers. External AI providers may charge separately for their services.

If the project becomes useful to you and you have a little to spare, voluntary donations can help cover development, access to models and APIs, and hardware compatibility testing. There is no obligation to contribute financially. Sharing the project and providing constructive feedback are welcome too.

[Buy me a coffee](https://buymeacoffee.com/Methuselas)

[<img src="assets/buy-me-a-coffee.png" alt="Buy me a coffee QR code" width="160">](https://buymeacoffee.com/Methuselas)

## The vision

Models will change. Capabilities will expand. Hardware will improve.

Your work, knowledge and continuity should remain yours.

**The Agent is the application. The model is the engine of thought.**

## Workbench showcase

[See the current development build and eight additional screenshots on the project website](https://methuselas.github.io/TesseractUI_Docs/#showcase). The gallery shows the Workbench, Models, Agents, Skills, web search and runtime logs. Screenshots are pre-alpha previews, not release qualification evidence.

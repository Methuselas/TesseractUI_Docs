# TesseractUI

### Amplify intelligence. Empower creativity. Build together.

**Pre-alpha · Local-first · Model-independent** · [Website](https://methuselas.github.io/TesseractUI_Docs/) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md)

> **The Agent is the application. The model is the engine of thought.**

[![A Local model finding and fixing a failing test in TesseractUI](assets/screens/chat-tools.webp)](https://methuselas.github.io/TesseractUI_Docs/)

TesseractUI is a desktop workbench for AI Agents. Your conversations, files, instructions and permissions belong to the application on your own computer. The model is a part you choose, and can change.

**There is no public download yet.** The project is in pre-alpha and is used every day for its own development. These pages say what works now, what is in progress and what is only a design. The screenshots show the current development build, and the interface is still being redesigned.

## What it does

- **Swap models in the middle of a chat.** If you run out of Claude session tokens, move to Codex or a Local model. The new model picks up where the last one left off. [Models and providers](architecture/inference/Model-Runtime.md)
- **Runs models on your own computer.** TesseractUI looks after llama.cpp for you, and helps you find a model that fits your graphics card. You can use your own llama server instead. [Internal Llama Server](architecture/inference/Internal-Llama-Server.md)
- **Sets up the server for you.** A guided page installs llama.cpp, Flyx or Strata, adds a model and starts it. [Internal Llama Server](architecture/inference/Internal-Llama-Server.md#guided-setup)
- **Draws images.** With a built-in engine, an image API or your own ComfyUI. [Image generation](guides/Image-Generation.md)
- **Keeps its place.** A work record shows what an Agent is doing and catches it repeating itself. [DLPFC](architecture/context/DLPFC.md)
- **Asks before it acts.** Choose Tool access (Read only, Ask for Approval or Full access) per Model, Agent or chat, and per Model choose whether it uses Tesseract's Tools or the provider's own. [Security](architecture/Security.md)
- **Uses the tools you already have.** Add outside MCP servers or import legacy Codex, Claude Code and OpenCode plugins, with explicit grants, a contained worker for OpenCode JS/TS plugins, and the same approvals and history as built-in Tools. [Tools](architecture/components/Tools.md)
- **Works as a Team.** A Lead plans and assigns work to other Agents, each with its own model and role. [Teams](architecture/Teams.md)
- **Shows its context.** The Context HUD shows how full the window is and what is in it, while older work stays available in the exact history. [Virtual Context Management](architecture/context/Virtual-Context-Management.md)
- **Goes with you.** Continue chats and answer approvals from your phone's browser. [Phone access](guides/Phone-Access.md)

## Models

| Source | State |
| --- | --- |
| Claude, Codex, Local | Essentially fully working |
| OpenCode | Working, including support for only free models |
| Antigravity | Working with Tesseract Tools; final qualification pending |
| Strata and Flyx servers | Packaged support built; live qualification pending |

## The hardware we design for

TesseractUI is meant for lower-end systems. **The target is an RTX 2080 with 32 GB of DRAM.** Testing on that class of machine is still to come.

It is built on a much larger computer, Unicron: an i9 14400k with an RTX 4090 and 128 GB of DRAM. You should not need one like it. [More about hardware](guides/Inference.md#the-hardware-we-design-for)

## Find your way around

**Start here**

| Page | About |
| --- | --- |
| [Architecture](architecture/Overview.md) | How the parts fit together |
| [Exec](architecture/Exec.md) | What runs, when, and who decides |
| [Security](architecture/Security.md) | Permissions, approvals and limits |
| [Amiga inspiration](architecture/Amiga-Inspiration.md) | Where the ideas come from |

**Agents**

| Page | About |
| --- | --- |
| [AAA overview](architecture/AAA/Overview.md) | Agents, Avatars and Archetypes |
| [Agents](architecture/AAA/Agents.md) · [Archetypes](architecture/AAA/Archetypes.md) · [Avatars](architecture/AAA/Avatars.md) | Work, role and identity |
| [Conversation Cast](architecture/AAA/Conversation-Cast.md) | Who takes part in a chat |
| [Teams](architecture/Teams.md) | Agents working together |

**Context**

| Page | About |
| --- | --- |
| [Virtual Context Management](architecture/context/Virtual-Context-Management.md) | What the model sees, and why |
| [Objectives](architecture/context/Objectives.md) | Keeping a goal in view |
| [Memory](architecture/context/Memory.md) | Lasting knowledge. In design |
| [DLPFC](architecture/context/DLPFC.md) | A work record for every Agent |

**Components**

| Page | About |
| --- | --- |
| [Components overview](architecture/components/Overview.md) | The kinds of parts and how they differ |
| [Commodities](architecture/components/Commodities.md) · [Libraries](architecture/components/Libraries.md) · [Devices](architecture/components/Devices.md) | Capabilities, shared functions and providers |
| [DataTypes](architecture/components/DataTypes.md) · [Tools](architecture/components/Tools.md) · [Skills](architecture/components/Skills.md) | Files, actions and know-how |
| [SDK](sdk/Overview.md) · [Component packages](sdk/Component-Packages.md) | Building your own: six kinds of component. In development |

**Models and guides**

| Page | About |
| --- | --- |
| [Models and providers](architecture/inference/Model-Runtime.md) | What is supported, and swapping |
| [Internal Llama Server](architecture/inference/Internal-Llama-Server.md) | Local models without the setup |
| [Local and remote inference](guides/Inference.md) | Which to choose, and hardware |
| [Image generation](guides/Image-Generation.md) | The built-in engine, APIs and ComfyUI |
| [Commands and Tools](guides/Commands-and-Tools.md) | What you can type in a chat, and every built-in Tool |
| [Phone access](guides/Phone-Access.md) | Using TesseractUI from your phone |

## Our mission

TesseractUI exists to amplify the strengths of artificial intelligence, compensate for its limitations, and foster ethical collaboration between humans and AI.

We promote accessibility, autonomy, transparency, mutual accountability, and the freedom to explore, create and contribute.

## Supporting TesseractUI

TesseractUI is intended to remain free and open source, without a subscription or paid feature tiers. AI providers may charge separately for their services.

If it is useful to you and you have a little to spare, a voluntary donation helps with development, access to models and hardware testing. Sharing the project and giving constructive feedback help too.

[<img src="assets/buy-me-a-coffee.png" alt="Buy me a coffee" width="160">](https://buymeacoffee.com/Methuselas)

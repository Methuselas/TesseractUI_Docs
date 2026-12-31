# Architecture

[Home](../README.md) · [Amiga inspiration](Amiga-Inspiration.md) · [Components](components/Overview.md)

> If correctness depends on a mechanism, build the mechanism. Do not ask a model to imitate it.

A model reasons. Everything that has to be *reliable* (memory, waiting, permissions, files, schedules) is done by software around it.

```mermaid
flowchart TD
    U[You: desktop or phone] --> W[Workbench]
    W --> H[Host and Agent Runtime]
    H <--> E[Exec<br/>scheduling, messages, resources]
    H --> C[Context Runtime and VCM]
    H --> M[Model Runtime]
    H --> T[Tool Commodity]
    H --> TE[Teams]
    C --> DB[(Exact history)]
    M --> D[Devices]
    D --> L[Internal Llama Server]
    D --> P[Claude, Codex, OpenCode]
    T --> B[Libraries]
    B --> DT[DataTypes]
    S[Skills, Archetypes, Objectives] -.->|guidance| H
```

*A picture of who works with whom. Arrows do not transfer permission.*

## The parts

| Part | Responsibility | State |
| --- | --- | --- |
| Workbench | What you see and click. It has no authority of its own | Working; a redesign is in progress |
| Host and Agent Runtime | [Agents](AAA/Agents.md), conversations, settings, [permission](Security.md) | Working |
| [Exec](Exec.md) | Scheduling, waiting, messages, resource leases | Working |
| [Model Runtime](inference/Model-Runtime.md) | Which Models exist, what they can do, what is loaded | Working |
| [Internal Llama Server](inference/Internal-Llama-Server.md) | Installs and runs llama.cpp for you | Working |
| [Context Runtime and VCM](context/Virtual-Context-Management.md) | What a model sees now, and how it finds what it does not | Working |
| [Objectives](context/Objectives.md) | The job, its rules and its corrections | Partly working |
| [DLPFC](context/DLPFC.md) | An Agent's sense of place in its work | Working; silent by default |
| [Memory](context/Memory.md) | What outlasts a conversation | Design |
| [Teams](Teams.md) | Several Agents, one durable workspace | Implemented; acceptance pending |
| [AAA](AAA/Overview.md) | Agent, Avatar, Archetype | Agents and Archetypes working; Avatars in design |
| [Components](components/Overview.md) | Commodities, Libraries, Devices, DataTypes, Tools, Skills | Working |
| [SDK](../sdk/Overview.md) | Building six kinds of component outside the application; in the end, TesseractUI's own components ship this way too | In development |

## One turn, step by step

1. You send a message to an Agent, in a chat with a folder and an access level.
2. The Host checks the request and records it.
3. Context Runtime decides what the model should see: recent messages, your marked Objective, the Archetype, Skills in force, and anything relevant from earlier.
4. If the Model is Local, the Model Runtime makes sure that it is loaded and fits.
5. The model answers, or asks for a Tool.
6. The Host checks that call, asks you if necessary, and the right Library carries it out.
7. The result goes back to the model and into the history. Steps 5 to 7 repeat until the turn is finished.

## Principles

- **Exact sources outrank summaries.**
- **Finding something is not permission to use it.**
- **A cache can always be thrown away.**
- **Installed does not mean loaded.**
- **Capabilities are reported, not assumed.**
- **Every piece of work has one owner,** and an answer that arrives too late cannot replace a newer one.
- **"Done", "checked" and "accepted" are three different things.**

## Designed for ordinary computers

The target system has an **RTX 2080 and 32 GB of memory**. This is why inactive Skills cost no context, why memory is measured before a model loads, and why a Team can take turns on one graphics card. Development takes place on a much larger machine. See [the hardware we design for](../guides/Inference.md#the-hardware-we-design-for).

## Built with

Rust for the runtime, SQLite for storage, Svelte 5 with Bits UI for the interface, and Tauri for the desktop application. Wasmtime runs packaged components. llama.cpp and llama-swap run Local models.

**Status:** pre-alpha, and used every day for its own development. See the [roadmap](../ROADMAP.md).

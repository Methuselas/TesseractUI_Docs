# Permissions and approvals

[Home](../README.md) · [Architecture](Overview.md) · [Tools](components/Tools.md)

A model can ask for anything. What actually happens is decided by the application, using settings that belong to you.

> Text never grants permission. Not the model's, not a Skill's, not an Archetype's, not a web page's.

## Asking for approval

With **Ask for Approval**, an Agent works until it reaches something that needs your decision. You then see:

- what it wants to do, and with which Tool;
- the files and folders concerned, first and as full ordinary paths;
- how long the request stays open.

You can allow that one call, allow a folder for the rest of the chat, or refuse. There is no answer that you give by accident: a request that nobody answers expires as a refusal, and the Agent is told so. An approval is recorded and can be used once. If the request would now do something different, the old approval does not cover it.

Requests from another chat appear as a notice. You can also answer [from your phone](../guides/Phone-Access.md).

[![Approval dialog with the exact command and the buttons Reject and Allow once](../assets/screens/approval.webp)](../assets/screens/approval.webp)

## Where the checks happen

Permission is checked when the operation runs, not only when it is offered. The conversation, the folder and the identity come from the Host with each call; a model cannot supply them.

```mermaid
sequenceDiagram
    participant M as Model
    participant H as Host
    participant O as You
    participant L as Library
    M->>H: edit this file
    H->>H: level, folder, protected places
    H->>O: allow?
    O-->>H: once / this folder / no
    H->>L: run exactly this call
    L-->>H: what really happened
    H-->>M: bounded result
```

## Two controls on a frontier Model

1. **Tool access** (Read only / Ask for Approval / Full access) limits Tesseract's own Tools only. Frontier Models default to Read only; Local Models default to Full. You can set it per Model, per Agent or per chat. Ask for Approval prompts before a change, a command, a web search/fetch or another folder; Full access runs commands as your Windows account without a sandbox.
2. **Use Tesseract Tools** (per Model; off by default for existing Claude Code, Codex and OpenCode Models) chooses which tool set the Model uses. Ticked: Tesseract's Tools stand in for the provider's own where Tesseract has one, and provider duplicates are switched off. Unticked: the Model uses its provider's own Tools for file, shell, web and Git work and Tesseract withholds its overlapping Tools; a Claude Code Model gains Claude Code's own Tools including its shell, governed by Claude Code's own permission mode (prompts off on Tesseract-launched sessions). Group Chat and closed turns keep Tesseract's Tools.

Provider-native tools and approvals remain the provider's; Tesseract does not claim native and Host approvals are unified. Where a provider cannot enforce a needed boundary, the protective restriction stays (for example Antigravity denies native side-effect Tools). Ticking Use Tesseract Tools gives one Tesseract permission control, record and history across Engines.

## Protected in every level

Some things stay protected even with Full access. Files that commonly hold credentials are withheld from the file Tools, and so are the application's own data and Git's internal data. On Windows, a file is held open by its real identity while it is being changed, so swapping a folder or link at the last moment does not redirect the write.

## What this is not

Full access is **not** a sandbox. A command runs as your Windows account and can do what you can do. Protections on the file Tools do not reach inside a program that a command starts. Use Ask for Approval, or Read only, when you want a decision at each step.

Packaged components are different. An SDK Device runs as [sandboxed WebAssembly](../sdk/Overview.md), reaches only what the Host has named for it, and cannot open files or start programs.

## Outside MCP servers and legacy plugins

Outside MCP servers and legacy plugins are not trusted by default, so their tools are treated as changing/Write. That means **Read only** withholds their tools, **Ask for Approval** asks you before each call, and **Full access** allows only tools that have been explicitly exposed and granted to that Agent.

- **Credentials are write-only.** Server environment variables and headers refer to named entries in the Host credential store, protected for your Windows account. Server metadata files, the Settings page, logs and error messages contain only the names, never the values.
- **Explicit actions only.** Imported or added servers start disabled. Opening the MCP or Plugins page, rescanning legacy stores or reading back status never launches a server, makes a network request or runs plugin code. **Test / Connect**, **Import**, **Refresh**, **Retry load** and an authorized tool call are explicit actions.
- **Your provider stores stay untouched.** Codex, Claude Code and OpenCode stores are scanned read-only. Import, refresh and removal work only on copies in TesseractUI storage and never write, rename or delete provider files. Each OpenCode Model runs with its own Tesseract-owned data/state folders beside its per-Model database, so the user's legacy `auth.json` cannot override the Model's key; an earlier build's imported credential rows are removed from that database before a turn (BUG-0367). Config and cache stay the user's so custom providers, permissions and Skills still load.
- **Local MCP servers** run through Exec's process custody with an explicit minimal environment, a fixed working directory, bounded messages, deadlines and process-tree cleanup. **Remote MCP servers** require HTTPS (loopback HTTP only when explicit), reject embedded credentials and redirects, do not use a proxy and carry Host-supplied credential headers.
- **OpenCode JS/TS legacy plugins** run only when you explicitly import, refresh or call their tools, inside a contained compatibility worker with an embedded pure-Rust JavaScript engine. The worker has no Host filesystem, network, process, environment or secret bindings; `eval`/`Function` and common host APIs are denied, and only the closed `@opencode-ai/plugin` shim exists. It runs under Exec's process-tree custody with memory/frame/time/result bounds and is killed and reaped on timeout or cancellation. Unsupported APIs fail closed with a listed reason. It cannot alter Exec, grants or policy and is not a general scripting surface; unconfined Node, Bun or WSH execution is forbidden.
- **Custom plugin tools** are namespaced, default to changing/Write, require explicit plugin enable, per-tool exposure and a per-Agent grant, and every call is recorded in the effect ledger with cancellation and result bounds. A plugin copy can be removed independently of its provider store.

**Status:** access levels, approvals and Host enforcement are implemented and accepted on development builds, and approvals have been checked from a physical phone. MCP servers, legacy plugin import and the contained OpenCode compatibility worker are implemented in development builds; Release application qualification and final acceptance are pending. Qualification of the security work on both hardware tiers is still to come.

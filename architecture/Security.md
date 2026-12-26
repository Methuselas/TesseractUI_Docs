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

## Protected in every level

Some things stay protected even with Full access. Files that commonly hold credentials are withheld from the file Tools, and so are the application's own data and Git's internal data. On Windows, a file is held open by its real identity while it is being changed, so swapping a folder or link at the last moment does not redirect the write.

## What this is not

Full access is **not** a sandbox. A command runs as your Windows account and can do what you can do. Protections on the file Tools do not reach inside a program that a command starts. Use Ask for Approval, or Read only, when you want a decision at each step.

Packaged components are different. An SDK Device runs as [sandboxed WebAssembly](../sdk/Overview.md), reaches only what the Host has named for it, and cannot open files or start programs.

**Status:** access levels, approvals and Host enforcement are implemented and accepted on development builds, and approvals have been checked from a physical phone. Qualification of the security work on both hardware tiers is still to come.

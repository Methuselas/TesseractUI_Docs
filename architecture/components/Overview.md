# Components

[Home](../../README.md) · [Architecture](../Overview.md)

TesseractUI is assembled from a small set of component kinds. Each has one job, and none of them can hand out permission. That stays with the Host.

| Component | In one sentence | Page |
| --- | --- | --- |
| Commodity | A named area of capability, with defined inputs, outputs and limits | [Commodities](Commodities.md) |
| Library | Reusable code that does the work | [Libraries](Libraries.md) |
| Device | The boundary to an outside system, such as a model server or the web | [Devices](Devices.md) |
| DataType | Recognises a file format and reads it for everyone else | [DataTypes](DataTypes.md) |
| Tool | A command that an Agent can call | [Tools](Tools.md) |
| Skill | Knowledge and method, in words | [Skills](Skills.md) |

```mermaid
flowchart TD
    A[Agent] -->|calls| T[Tool]
    T --> TC[Tool Commodity]
    TC -->|asks| H[Host: may this Agent do this, here?]
    H -->|yes| L[Library]
    L -->|understands files with| DT[DataTypes]
    L -->|reaches outside through| D[Device]
    S[Skill] -.->|guides| A
```

## Which one is it?

Take "search the web" as an example:

- **web_search** is the *Tool*: the command the Agent sees.
- The *Tool Commodity* is the one route every call takes, so checking, recording and limits happen in one place.
- The *Web Library* validates the request, applies the limits and shapes the answer.
- The *Web Device* makes the network connection.
- A research *Skill* might tell the Agent how to judge the sources it finds.

The separation lets each part be replaced or tested alone. It is also what makes the [SDK](../../sdk/Overview.md) possible: Libraries, DataTypes, Tools, Devices, Commodities and plain Agent Skills are the six kinds of component that a contributor will be able to package. That is the target: the first five have a package format; Device packages run, and Tool packages can be switched on as narrower names for built-in functions. Plain Skills are not packaged: they stay folders with a `SKILL.md`. SkillForge skillsets are built with PASS, not with the SDK.

## One file each, eventually

The plan is to publish every one of TesseractUI's own components in these six kinds through the SDK and remove them from the main executable, so that each can be replaced on its own. To replace one, you will drag the new file (or Skill folder) into place and reload the application. The trusted core (Host, Exec, permissions, stored data, adapters, handlers and runtimes) stays native. Most components are still built in today, and the [SDK page](../../sdk/Overview.md#where-this-is-going-everything-becomes-a-component) shows how far this has come.

## Underneath

[Exec](../Exec.md) schedules the work, carries messages and leases resources. *Assigns*, such as `LIBS:` or `SKILLS:`, are stable logical names for locations, so a component never needs to know where a folder really is. Both ideas [come from the Amiga](../Amiga-Inspiration.md).

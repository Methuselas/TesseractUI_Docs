# Commodities: named areas of capability

[Architecture](../Overview.md) · [Components](Overview.md)

A Commodity gives an area of capability a name, a contract and a set of limits. It answers "what can this part of the system do, and what goes in and out?"

It deliberately does very little else. A Commodity does not implement the operations, schedule them, authorise them or own a process. Libraries implement, Exec schedules, the Host authorises, and Devices reach the outside. Keeping those apart means that a new capability never brings its own private scheduler or permission system with it.

```mermaid
flowchart LR
    R[Request] --> C[Commodity<br/>contract and limits]
    C --> H[Host<br/>authority]
    H --> L[Library<br/>implementation]
    L --> X[Exec<br/>scheduling]
    L --> D[Device<br/>outside systems]
```

## The Commodities

| Commodity | Covers | State |
| --- | --- | --- |
| Tool | Finding and calling every Tesseract Tool, for every kind of Model | Implemented |
| VCM | Keeping a long conversation inside a finite context window | Implemented; the default for Local conversations |
| Skill | Finding, opening and applying Skills | First version implemented |
| Teams | The capabilities a Team member can use to coordinate | Implemented as an interface over the Teams runtime |
| Server | Managed inference servers | Architecture defined; managed llama.cpp works today |
| Memory | Knowledge that outlives one conversation | Design |
| Schedule | Time, dates, calendars and planned work | Planned |
| Computer Control | Operating other applications | Proposed |

### Tool Commodity

The single route for model-facing calls. It reads the catalogue of active Libraries, offers each Agent only what applies to it, passes the call to the Host for authorisation, and returns one bounded result. Local, Claude Code, Codex and OpenCode sessions all use the same definitions, so a Tool means the same thing whichever Model calls it. See [Tools](Tools.md).

### VCM Commodity

Works on one conversation that the Host has already authorised. It derives summaries and an index from the exact history and never replaces that history. See [Virtual Context Management](../context/Virtual-Context-Management.md).

### Skill Commodity

Looks after one collection of Skills for the whole application. See [Skills](Skills.md).

## Amiga note

On the Amiga, a Commodity was a small utility that the Commodities Exchange managed as one of a family. TesseractUI keeps the idea of small, named, centrally managed utilities. It does not reproduce the original programming interface.

**Status:** the Commodity contract is approved, and the Tool, VCM and Skill Commodities are in use in development builds. Third-party Commodities will need the later stages of the [SDK](../../sdk/Overview.md): a `.commodity` package is checked and listed today, but not composed. The built-in ones are meant to be published through the SDK and leave the executable.

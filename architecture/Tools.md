# Tools

[Architecture](Overview.md) · [Skills](Skills.md) · [DataTypes](DataTypes.md)

Tools connect semantic reasoning to executable capabilities. A model can request an operation rather than merely describe what the operation would do.

```mermaid
flowchart LR
    A[Agent / model request] --> H[Host authorization]
    H --> T[Tool Commodity]
    T --> L[Providing Library / Device]
    L <--> E[Exec mechanics]
    L --> R[Correlated bounded result]
    R --> A
```

The Tool Commodity is the brokered control surface. Libraries implement reusable operations; Devices isolate external systems. The Host authorizes the specific operation and target. Scope is supplied by authenticated Host state, not by a model's assertion that it has permission.

Tools may observe data or have controlled effects. Tesseract-side access settings distinguish read-only from full capabilities; full access is not unlimited authority. Provider-native tools retain their own permission vocabulary and execution behavior. Tesseract-side Tools are intended to be offered alongside supported native tools, not to disable them.

A Skill may guide a model in using a Tool, but it does not expand the Agent's permissions. An Archetype may describe professional responsibility, but it does not authorize execution. DataTypes can supply recognized artifact information to a Tool, but recognition alone does not authorize disclosure.

The long-term aim is to give local models useful capabilities comparable to those provided by frontier environments while allowing supported frontier models to use Tesseract's own capabilities. Tool schemas and results themselves cost context, so claims of efficiency require measurement.

**Status:** Tool Commodity and several mediated operations have implemented foundations. Local models can read and edit workspace files and, with Full access and an assigned folder, run commands: foreground commands up to ten minutes, and managed background jobs whose output can be followed across turns. Provider-specific delivery, additional capabilities, integration and usability remain incomplete. This is not a promise of universal sandboxing or of identical Tool support across providers.

### Parallel Workspace pilot

Development source includes an opt-in Windows pilot for exactly two independent Workspace read or glob calls in the same native tool round. It requires an authorized workspace, active Virtual Context Management, and a resident Local model that reports native parallel tool support and a known context window. Eligible calls share one model continuation, with both results paired and recorded in the original call order. Other valid batches use serial execution.

The pilot was qualified with llama-swap and qwen3.8-27b-coder. It is off by default. Start an isolated development host with `TESSERACT_LOCAL_PARALLEL_TOOLS=1` to opt in.

## Current development build

Consecutive calls appear in a collapsible Tools group with counts and status. Open a call to inspect its recorded input, output, and duration when available. Provider-exposed thinking has its own group, and assistant messages stay in conversation order.

Actual pre-alpha interface screenshots. Select an image for the original resolution. These illustrate the interface, not complete feature qualification.

**Built-in web search** — Configure available search engines separately from Agent permissions.

[![Web search settings with an Add search engines dialog](../assets/TesseractUI_Built-in_Web_Search.png)](../assets/TesseractUI_Built-in_Web_Search.png)


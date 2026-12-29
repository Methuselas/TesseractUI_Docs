# Devices: the boundary to the outside

[Architecture](../Overview.md) · [Components](Overview.md) · [Models and providers](../inference/Model-Runtime.md)

A Device is where TesseractUI meets something it does not control: a model server, a provider's program, a web service. Everything that is particular to that system stays inside its Device. The rest of the application sees ordinary requests, results and cancellation.

A Device does not pretend that all systems are alike. If one provider reports an effort setting and another does not, you see the setting for the first and not for the second.

## Inference Devices

| Device | Talks to | State |
| --- | --- | --- |
| llama-swap | The managed llama.cpp runtime, or a llama-swap / llama-server you run yourself | Working |
| Claude | Claude Code | Working |
| Codex | Codex | Working |
| OpenCode | OpenCode, with an option to allow free models only | Almost complete |
| Antigravity | Antigravity | In development |
| Anthropic API | The Anthropic Messages API directly | Built, not yet qualified |
| Flyx | A Flyx server that you manage | In development |
| Strata | A Strata server, through a packaged WebAssembly component | In development |

## Other Devices

| Device | Purpose |
| --- | --- |
| Web | Bounded page retrieval, and search through a contained SearXNG-compatible engine |
| WebAssembly | Runs Devices built with the SDK in a sandbox |

## What a Device must do

- **Report what is there.** Models, context sizes and options come from the system itself.
- **Correlate.** Each answer belongs to one request. A late answer to a cancelled request is not mistaken for the current one.
- **Cancel honestly.** If the other side does not confirm that it stopped, the application must not claim that it did.
- **Stay in its place.** A Device holds no conversation history and gives no permissions.

## Packaged Devices

Devices are the first component kind that can be built outside the application. A packaged Device is a WebAssembly component with a small, closed set of abilities: describe itself, discover, activate, validate and infer. It can send HTTP requests only to the endpoints the Host has named for it. Every call starts with fresh memory and has limits on memory, time and output.

Strata support is built in this way, which makes it the first real test of the [SDK](../../sdk/Overview.md). Its component source is in the application repository at `devices/strata`, and the Host-side packaged Device runtime is `crates/devices/tesseract-wasm-device`. The other built-in Devices are meant to follow, so that a Device can be replaced on its own by swapping one file and reloading.

Flyx remains an externally managed server today: TesseractUI reads and verifies the served model and can observe its `/v1/load` state, but does not yet start, stop, load or switch it. That lifecycle work needs the Host custody and shared residency decisions recorded in the Devices work plan.

**Status:** the Device layer is implemented. Each provider is qualified separately; see [Models and providers](../inference/Model-Runtime.md).

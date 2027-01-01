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
| OpenCode | OpenCode, with an option to allow free models only | Working. Each Model gets its own data/state folders beside its `opencode.db`; a legacy user `auth.json` cannot override the Model's key (BUG-0367 fixed) |
| Antigravity | Antigravity | Native Host adapter with Tesseract Tools; live checked with known limits (model omits declarations for `run`, `pdf_edit`, `plan_update`, `transform_image`; MCP tool calls time out at 3 minutes); final qualification pending |
| Anthropic API | The Anthropic Messages API directly | Native Host adapter is the production path; packaged SDK component built; Tesseract tool loop pending |
| Flyx | A Flyx server that TesseractUI manages, or one you run yourself | Host-managed server and packaged SDK Device implemented; install, restart and packaged turns pass; live server/model qualification pending |
| Strata | A Strata server, through a packaged WebAssembly component | Packaged SDK Device implemented; install, restart and installed control tests pass; live server qualification pending |

## Other Devices

| Device | Purpose |
| --- | --- |
| Web | Bounded page retrieval with main-content extraction, a short-lived page cache and redirect-host reporting; search through a contained RustXNG/SearXNG-compatible engine or hosted Brave/Exa with Owner API keys (protected write-only); blocked and only-these-sites lists |
| WebAssembly | Runs Devices built with the SDK in a sandbox |
| Image | Image APIs, your own image server and [ComfyUI](../../guides/Image-Generation.md) |
| Speech | Speech to text and text to speech on your computer |

## What a Device must do

- **Report what is there.** Models, context sizes and options come from the system itself.
- **Correlate.** Each answer belongs to one request. A late answer to a cancelled request is not mistaken for the current one.
- **Cancel honestly.** If the other side does not confirm that it stopped, the application must not claim that it did.
- **Stay in its place.** A Device holds no conversation history and gives no permissions.

## Packaged Devices

Devices are the first component kind that can be built outside the application. A Device `0.1.0` package is a WebAssembly component with a small, closed set of abilities: describe itself, discover, activate, validate and infer. It can send HTTP requests only to the endpoints the Host has named for it. Device `0.2.0` packages add Host-mediated model control observation and named process profiles, still granted only by the Host. Every call starts with fresh memory and has limits on memory, time and output.

Strata and Flyx support are built in this way. Their component sources are in the application repository at `devices/strata` and `devices/flyx`; the Anthropic API component is at `devices/anthropic-api`; the Host-side packaged Device runtime is `crates/devices/tesseract-wasm-device`. A packaged Flyx Device is selected for Local discovery and inference when its package is installed, with the native path kept only as a fallback while no package is installed. The other built-in Devices are meant to follow, so that a Device can be replaced on its own by swapping one file and reloading. The native provider adapters described below are part of the trusted core and stay in the application.

Flyx now has a Host-managed server lifecycle: the owner configures an existing `flyx-models.json` read-only, and TesseractUI can start, load, switch, unload and stop only the server it launched. It also exposes the managed server's own dashboard in the Devices page. Servers started outside TesseractUI are only read and verified.

Claude, Codex, OpenCode and Antigravity remain trusted native Host adapters because they drive provider CLI programs and need persistent provider identity and provider-specific tool confinement. Their production adapters share the SDK's framing and protocol codecs where the contract allows. Claude and OpenCode production turns now bind each CLI attempt to a Host-configured process session (`tesseract_exec::process_session`): the Host selects the executable, arguments, cleared environment, working directory, limits and process-tree custody, validates the provider-effect frame shapes before delivery, redacts configured secrets from inbound frames, and keeps persistent provider session identity in Host anchors. The frame ceiling is 64 MiB end to end for image parity. The direct stdio factories remain the trusted fallback for probe and discovery paths. The Anthropic API SDK package is built, but the native Host adapter remains the production path until its capabilities and composition are established. A packaged SDK guest that bridges arbitrary provider CLI stdio is not enabled: the Host grants `device.process.primary` only with a Host-side `SessionFramePolicy` guard for outbound effects and inbound redaction, and otherwise keeps provider CLIs in the trusted native adapters.

**Status:** the Device layer is implemented. Each provider is qualified separately; see [Models and providers](../inference/Model-Runtime.md).

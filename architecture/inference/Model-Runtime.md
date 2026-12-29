# Models and providers

[Home](../../README.md) · [Architecture](../Overview.md) · [Internal Llama Server](Internal-Llama-Server.md) · [Inference guide](../../guides/Inference.md)

The Model Runtime is where an Agent meets the intelligence it uses. It knows which Models are configured, what each can do, what each needs from the hardware, and which are loaded. The provider-specific work happens in [Devices](../components/Devices.md).

## Where the project stands

| Model source | State |
| --- | --- |
| **Local**, through the [Internal Llama Server](Internal-Llama-Server.md) or your own llama-swap / llama-server | Essentially fully working |
| **Claude**, through Claude Code | Essentially fully working |
| **Codex** | Essentially fully working |
| **OpenCode** | Native Host adapter implemented, including support for using only free models; last live check pending |
| **Antigravity** | Native Host adapter runs, but does not receive Tesseract Tools or Skills yet |
| **Anthropic API** | Direct native connection is the production path; packaged SDK component is built; Tesseract tool loop pending |
| **Strata**, **Flyx** | Packaged SDK Devices built; Host-managed Flyx lifecycle and package install/restart tests pass; live server/model qualification pending |

You sign in to a provider with your own account or key, and its own terms and costs apply.

With OpenCode, "free models only" is a setting on the Model. When it is on, only models with a published price of exactly zero may run. The catalogue leaves out paid and unverifiable models and tells you how many it left out.

## Swap models in the middle of a chat

**You can change models in a conversation, and the new one picks up where the last one left off.** If your Claude session runs out of tokens, move the chat to Codex, or to a Local model, and carry on.

```mermaid
flowchart LR
    C[Claude<br/>session limit reached] -->|swap| X[Codex continues]
    X -->|swap| L[Local model continues]
    H[(Your conversation<br/>in TesseractUI)] --- C
    H --- X
    H --- L
```

- For another model from the *same* provider, use the Model selector in the chat.
- For a *different* provider, select an Agent that uses it. The conversation stays the same.

This works because the conversation is TesseractUI's record, not the provider's session. The new model starts a session of its own and receives the conversation so far. What does not move is anything that existed only inside the old provider's session, such as its hidden reasoning or its cache. A model with a smaller context window will also hold less of a long history at once.

In this chat, one Agent fixed a bug on a 27B model. Another took over on a 9B model and explained the change from the shared history:

[![One conversation continued by a second Agent on a different model](../../assets/screens/model-swap.webp)](../../assets/screens/model-swap.webp)

## Capabilities are reported, not assumed

Context size, effort levels, approval modes and image support come from the provider or the server. If it does not report something, TesseractUI does not invent it. This is why two Models can have different settings pages.

## Sharing the hardware

For Local models, the runtime also has to fit weights, context and working buffers into real memory. See [Internal Llama Server](Internal-Llama-Server.md#memory-measured-before-loading).

**Status:** in daily use in development builds, including swapping between models within a chat.

## Current development build

[![Add Model dialog with the available providers](../../assets/TesseractUI_Supported_Models.png)](../../assets/TesseractUI_Supported_Models.png)

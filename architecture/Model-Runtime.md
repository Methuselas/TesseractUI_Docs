# Model Runtime and Devices

[Architecture](Overview.md) · [Inference guide](../guides/Inference.md)

The Model Runtime governs semantic model and backend concepts above Exec's generic resource machinery. Its concerns include model artifacts, instances, supported capabilities, leases, residency and inference selection.

A Device is the boundary through which TesseractUI reaches a specialized system. For inference, this may be a local model server, a remote API or a supported external Agent environment. Devices normalize ownership, lifecycle and correlation without flattening provider-specific behavior into an imaginary universal interface.

```mermaid
flowchart LR
    A[Agent work] --> M[Model Runtime]
    M --> D1[Local Device]
    M --> D2[Remote API Device]
    M --> D3[External Agent Device]
    D1 --> L[Local model server]
    D2 --> R[Provider API]
    D3 --> E[Provider environment]
```

Different models expose different capabilities. Context limits, reasoning modes, effort controls, output options, tool interfaces and multimodal support must reflect the actual backend. A missing feature is not assumed merely because another provider offers it.

## Model independence

An Agent's identity and durable work are not the model's native inference session. The design allows an inference engine to be unavailable or replaced without making the Agent disappear. That does not mean arbitrary native session migration is currently supported. The planned AAA Cast binds a conversation to an Engine profile; cross-Engine continuity would be provided by eligible history, guidance and Memory rather than pretending native sessions are interchangeable.

## Resources

Local inference competes for hardware resources. Resident model weights, inference buffers, active context/KV cache and system RAM needs must be considered. Model-specific serving and GPU mechanisms remain outside the domain-neutral Exec core. VCM manages semantic context; physical KV-cache placement is a separate concern.

**Status:** working development foundation, with provider qualification, tuning controls and reliable server setup still required before public Alpha. The preferred future default is managed llama-server; a usable external server configuration is acceptable for the initial Alpha.

## Current development build

Actual pre-alpha interface screenshots. Select an image for the original resolution. These illustrate the interface, not complete feature qualification.

**Model management** — Configured inference profiles and connection status in one place.

[![Models settings list showing local and provider-backed profiles and connection checks](../assets/TesseractUI_Models_Page.png)](../assets/TesseractUI_Models_Page.png)

**Provider selection** — The development build’s Add Model menu lists local and external inference options.

[![Add Model dialog with Codex, Claude Code, Anthropic API, OpenCode, Antigravity and Tesseract](../assets/TesseractUI_Supported_Models.png)](../assets/TesseractUI_Supported_Models.png)

**Model configuration** — Provider-specific model, approval and sandbox settings shown for a Codex profile.

[![Edit Codex Model screen showing provider-specific configuration fields](../assets/TesseractUI_Model_Settings.png)](../assets/TesseractUI_Model_Settings.png)


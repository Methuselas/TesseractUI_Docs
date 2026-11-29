# Local and remote inference: what to expect

[Home](../README.md) · [Model Runtime](../architecture/Model-Runtime.md)

This is an explanatory guide for prospective users, not installation instructions. TesseractUI is still pre-alpha; supported configurations will be documented at release.

## Choosing where inference runs

| Mode | Main considerations |
| --- | --- |
| Local model | Hardware capacity, model quality, inference speed and supported backend capabilities |
| Remote API | Provider capabilities, availability, usage costs and the information sent to the provider |
| External Agent environment | Provider-native sessions, permissions, supported tool channels and configuration |

TesseractUI intends to let users choose according to their work and resources. Support is qualified individually. A backend being compatible in principle does not establish that it is already supported by TesseractUI.

## Why model size and context matter

Local inference needs memory for model weights, runtime buffers and the active context/KV cache. Quantization can reduce weight memory, but longer context and concurrent workloads still consume resources. Advertised maximum context is not necessarily a practical serving configuration on a particular GPU.

VCM addresses the semantic working set independently of the model's physical KV placement. A smaller active context can be useful when older eligible historical information remains retrievable. The system-RAM acceleration cache is separate from inference VRAM usage.

The development effort considers consumer-class machines as well as larger workstations. A final hardware minimum, guaranteed context size or generation-speed claim has not been established.

## Local-first and data ownership

Application history is designed to remain locally owned. Selecting remote inference or an external network Tool may transmit information to another system. Users should consider the provider's terms, retention and access practices when choosing those services.

The application is intended to be free; third-party inference and APIs may have independent costs. No purchase or donation is a condition of using TesseractUI itself.

## Setup direction

Reliable external inference server configuration is the minimum acceptable initial Alpha path. Managed llama-server is the preferred default experience. Exact installation instructions, backend versions, tested hardware and supported provider controls will be published once they are qualified.

# Internal Llama Server

[Home](../../README.md) · [Models and providers](Model-Runtime.md) · [Inference guide](../../guides/Inference.md)

TesseractUI can run Local models by itself. It installs and manages [llama.cpp](https://github.com/ggml-org/llama.cpp), with [llama-swap](https://github.com/mostlygeek/llama-swap) to control loading, so you do not have to set up a server, write a configuration file or keep a console window open.

```mermaid
flowchart LR
    R[Settings: Runtime<br/>install the engine] --> G[Settings: Get models<br/>find and download]
    G --> T[Model Tuning<br/>adjust if you like]
    T --> C[Chat]
```

## Guided setup

The **Set up** page asks which server you want: TesseractUI's own, Flyx or Strata. It installs what is missing, adds the model you choose and starts it. You are asked to pick a build only when more than one could fit your computer.

- **Your own server** and **Flyx** can use any model you have downloaded.
- **Strata** downloads its models with its own installer, which TesseractUI runs for you.
- Already have Flyx or Strata? TesseractUI can use and update your installation instead of adding a second one.

You can choose the folder engines are installed in, and watch every server under **Monitors**. Guided setup is new and still being tested.

## Install the engine

The **Servers** page downloads official release builds and checks each file against its published digest before using it. Earlier versions are kept, so you can go back if an update causes trouble. The engine starts and stops with TesseractUI.

## Get a model

**Get models** searches Hugging Face for GGUF files and tells you, in ordinary words, whether each version should fit your graphics card and what quality to expect.

A download shows its progress and can be paused and continued. The file is kept only if its size, its SHA-256 checksum and its GGUF structure are right. One click then adds it as a Model.

It does not yet handle files split into parts, models that need a Hugging Face account, or the extra vision files of image models. Deleting a downloaded model from inside the application is also still to come.

[![Get models page listing models that should fit this computer](../../assets/screens/get-models.webp)](../../assets/screens/get-models.webp)

## Memory, measured before loading

A model that almost fits is worse than one that does not: the whole computer slows down. TesseractUI asks the engine what a configuration needs *before* loading it, and loads it only if there is room.

| Control | Effect |
| --- | --- |
| Graphics memory to leave free | A reserve for each GPU, 10% by default |
| System memory allotment | An optional ceiling; 33% is the recommended share |
| Preferred and minimum context | The largest context that fits is used, never less than your minimum |
| K/V type and placement | Trade precision, speed and space for the model's working memory |
| Slots | How many conversations one loaded model can serve at once |

If a new Model needs the space, only what must be unloaded is unloaded.

[![Runtime page with the installed engine and the resource limits](../../assets/screens/runtime.webp)](../../assets/screens/runtime.webp)

## Several models on one card

When a chat needs a Model that is not loaded, the switch is automatic. The current one is unloaded if there is no room for both, and the new one is loaded. Reused parts of a conversation do not have to be read again while they are still in the engine's cache.

The state of a conversation can also be saved to an SSD and restored later. There are two separate switches, one for when a Model is unloaded and one for when another conversation takes its slot. Both are off by default. Restoring avoids re-reading the conversation, but in our measurements on an RTX 4090 the complete switch was *slower* than simply reading it again. Treat this as an option for special cases, not as a speed setting.

## Tuning

The **Model Tuning** tab has the settings of the engine in one place, and changes apply the next time the Model is used. The defaults are meant to be usable without opening it.

## Using your own server

You can connect a llama-swap or llama-server that you run yourself. TesseractUI uses it and leaves its management to you. Two other local servers, **Strata** and **Flyx**, can be installed, updated and managed from TesseractUI, including editing Flyx presets. Live server and model qualification for both is still pending.

| | Managed | Your own server |
| --- | --- | --- |
| Installing and updating | TesseractUI | You |
| Loading and unloading | TesseractUI | Your server |
| Memory limits | Enforced before loading | Your server's settings |

## Research on llama.cpp

Alongside the application there is experimental work on a fork of llama.cpp. None of it is in TesseractUI yet.

- **Hybrid K/V cache.** Part of the model's working memory stays on the GPU up to a limit and the rest lives in system memory. This allows a longer context on a smaller card. With staged transfers and about the same graphics memory, it generated 1.7 to 1.8 times as fast as keeping that cache on the CPU. Keeping everything on the GPU remains much faster whenever it fits.
- **Multi-token prediction.** Some models can predict several tokens per step. At equal placement, generation was 1.4 to 3.3 times faster in our tests with a 26B and a 27B model at a 32K context.

These are measurements on one RTX 4090. The results on an 8 GB card are not known yet.

## Limits today

Automatic GPU detection covers NVIDIA cards, and the managed runtime has been developed on Windows. The complete path from an empty 8 GB computer to a working chat still has to be proven on our [target machine](../../guides/Inference.md#the-hardware-we-design-for).

**Status:** implemented and in daily use in development builds.

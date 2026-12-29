# Local and remote inference: what to expect

[Home](../README.md) · [Models and providers](../architecture/inference/Model-Runtime.md) · [Internal Llama Server](../architecture/inference/Internal-Llama-Server.md)

This guide explains the choices. It is not an installation manual, because TesseractUI has not been released yet.

## Where should the thinking happen?

| | Local | Claude, Codex or OpenCode |
| --- | --- | --- |
| Runs on | Your computer | The provider's computers |
| Cost | Hardware and electricity | Your plan or API use; OpenCode also has free models |
| Privacy | The request stays on your computer, unless a Tool goes online | The provider receives what the request needs |
| Quality | Depends on the model that fits | The strongest models available |
| Limits | Memory and speed | Session, usage and rate limits |

You do not have to choose once and for all. **Start a chat with Claude, and if you run out of session tokens, swap to Codex or a Local model. The new one picks up where the last one left off.** [How swapping works](../architecture/inference/Model-Runtime.md#swap-models-in-the-middle-of-a-chat).

## The hardware we design for

TesseractUI is designed for lower-end systems first.

| | Target system | Build machine ("Unicron") |
| --- | --- | --- |
| Graphics | RTX 2080, 8 GB | RTX 4090, 24 GB |
| Memory | 32 GB | 128 GB |
| Processor | | i9 14400k |

Unicron is where the project is developed and measured. The target system is the promise. If a feature is only pleasant on a 4090, it is not finished. Final qualification on the target system has not been done yet, and no minimum specification has been announced.

You can also use TesseractUI without a powerful graphics card by working with provider models.

## What uses the memory

- **Weights:** the model itself. A smaller quantisation needs less space and gives up some quality.
- **Context (K/V cache):** the model's working memory. It grows with the length of the conversation.
- **Everything else:** your browser, your game, the desktop.

TesseractUI measures what a Model needs before loading it, leaves a reserve that you can change, and picks the largest context that fits. **Get models** gives you its judgement before you download anything.

A smaller context is less of a handicap than it sounds. [Virtual Context Management](../architecture/context/Virtual-Context-Management.md) condenses older parts and looks up the exact originals when they matter.

## Local servers

| Choice | For whom |
| --- | --- |
| [Internal Llama Server](../architecture/inference/Internal-Llama-Server.md) | Most people. TesseractUI installs and runs llama.cpp |
| Your own llama-swap or llama-server | If you already have one, or want full control |
| Strata, Flyx | Host-managed/packaged support built; package install/restart tests pass; live server/model qualification pending |

Strata and Flyx suit different hardware. Flyx, for example, needs a newer generation of card than the RTX 2080.

## Data and cost

Your history is stored on your computer. Choosing a provider sends that provider what the request needs, under its own terms. TesseractUI itself is intended to be free. Providers may charge.

# Virtual Context Management (VCM)

[Architecture](../Overview.md) · [Objectives](Objectives.md) · [Memory](Memory.md) · [Roadmap](../../ROADMAP.md)

A model's context window limits the information available for a particular inference request. It is not a suitable boundary for the lifetime of a conversation or for all information the application can retain.

VCM treats context as a managed working set. The Context Runtime answers: *Given everything this Agent is allowed to access, what should enter this specific semantic dispatch?*

## Four levels

```mermaid
flowchart TB
    L0["L0 · Active context<br/>Model-facing working set"]
    L1["L1 · Warm context<br/>Reconstructible RAM acceleration"]
    L2["L2 · Summarized context<br/>Durable overviews and integrity information"]
    L3["L3 · Exact history<br/>Original records and source evidence"]
    L3 -->|derive qualified overviews| L2
    L3 -->|index eligible sources| L1
    L1 -->|candidate references| C[Context Runtime / qualification]
    L2 -->|qualified projection| C
    L3 -->|re-read exact evidence| C
    C -->|bounded admission| L0
```

This is a conceptual hierarchy, not four copies of the same database and not a physical GPU-memory hierarchy.

| Level | Meaning | Authority |
| --- | --- | --- |
| L0 | The selected material supplied to the model | Working projection, not durable truth |
| L1 | Temporary lexical/reference acceleration in ordinary system RAM | Disposable; no authorization authority |
| L2 | Durable summaries and supporting integrity information | Derived; must meet qualification requirements |
| L3 | Exact conversation records and original evidence | Authoritative historical source, subject to authorization |

## What happens as a conversation grows?

1. **Nothing, for a while.** As long as the next request fits, the conversation is sent as it is.
2. **Compaction, when it is needed.** When the next request would reach the Agent's compaction point, 90% of the usable space by default, the older part is condensed. You can change the point for each Agent.
3. **One summary, of what is new.** Only material that has not been summarised yet is condensed. Recent messages stay exact, and your marked [Objective, Constraints and Corrections](Objectives.md) are quoted word for word.
4. **Lookups.** If your message mentions something that is no longer in view, the application searches the exact history for it. The model can also search for itself with `recall_conversation`.

Exact source material is read again and checked before it is delivered. Summaries help with orientation, but they do not replace the source when precision matters. A search that could not cover everything must say so. It must not report that nothing was found.

## The Context HUD

You do not have to guess what is happening. The ring at the top of the window shows how full the context is, and opens the Context HUD.

[<img src="../../assets/screens/context-hud-panel.webp" alt="Context HUD with capacity, conversation memory, stored history and usage" width="420">](../../assets/screens/context-hud-panel.webp)

| Section | Shows |
| --- | --- |
| Capacity | How much of the window is in use, and its limit |
| Working context | The size of the last request the model accepted |
| Conversation memory | Whether VCM is on, and when it will compact |
| Stored history | How much exact history is kept, by kind |
| Usage | Tokens in and out, how much came from cache, and speed |

Values that TesseractUI has to estimate are marked as estimates. Values reported by the provider are shown as such.

## Adaptation to hardware

The resource policy uses available system RAM and expected additional inference demand, not a fixed allocation derived solely from installed RAM. One Host-wide budget governs retained caches and temporary processing allocations across operations. Under pressure, reconstructible acceleration can be reclaimed before new work is deferred.

For scale: on a 32 GB computer the cache aims for at most 2 GiB and leaves 2 GiB of headroom. On a 128 GB computer it aims for 8 GiB. It shrinks under pressure.

The L1 cache does not consume model-context tokens simply by existing. Its entries accelerate discovery and can decay, be reinforced through use or be evicted. Retention is separate from validity: a warm entry can still be ineligible to use. Losing an index or restarting the application does not delete exact history.

This is particularly useful on ordinary consumer hardware, where inference weights and KV cache already compete for limited memory. VCM's system-RAM cache is not a GPU KV cache, and VCM is not a mechanism for enlarging a model's native context window.

## What VCM does not promise

VCM does not guarantee perfect recall, instant searching of arbitrarily large histories, universal provider compatibility or infinite context. It is designed to preserve access to authorized history through bounded operations. Actual resource limits and failures must remain visible rather than masquerading as a completed negative result.

## Local models and providers

VCM manages the context of **Local** models. Claude Code, Codex and other provider environments compact their own sessions. In both cases the exact conversation is stored by TesseractUI, and a provider model can search it with `recall_conversation`, which is why you can [swap models in the middle of a chat](../inference/Model-Runtime.md#swap-models-in-the-middle-of-a-chat).

**Status:** VCM is the default for Local conversations in development builds. Writing a summary still costs time on Local reasoning models, which is why it now happens only when the space is needed. Long-term [Memory](Memory.md) is a separate design.

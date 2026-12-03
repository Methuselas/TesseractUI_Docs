# Virtual Context Management (VCM)

[Architecture](Overview.md) · [Roadmap](../ROADMAP.md)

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

The active context may contain a recent exact tail and qualified overview rather than every earlier turn. When an older fact matters, authorized retrieval can locate candidate evidence. Exact source material is re-read and checked before delivery. Summaries are useful for orientation, but are not a substitute for the source when precision matters.

The intended long-history search can proceed through bounded, resumable slices. A partial scan must report that it is incomplete; it must not silently declare that no match exists or represent a partial ranking as complete. Authorization, source integrity and current eligibility remain necessary when resuming or delivering a result.

## Adaptation to hardware

The resource policy uses available system RAM and expected additional inference demand, not a fixed allocation derived solely from installed RAM. One Host-wide budget governs retained caches and temporary processing allocations across operations. Under pressure, reconstructible acceleration can be reclaimed before new work is deferred.

The L1 cache does not consume model-context tokens simply by existing. Its entries accelerate discovery and can decay, be reinforced through use or be evicted. Retention is separate from validity: a warm entry can still be ineligible to use. Losing an index or restarting the application does not delete exact history.

This is particularly useful on ordinary consumer hardware, where inference weights and KV cache already compete for limited memory. VCM's system-RAM cache is not a GPU KV cache, and VCM is not a mechanism for enlarging a model's native context window.

## What VCM does not promise

VCM does not guarantee perfect recall, instant searching of arbitrarily large histories, universal provider compatibility or infinite context. It is designed to preserve access to authorized history through bounded operations. Actual resource limits and failures must remain visible rather than masquerading as a completed negative result.

**Status:** VCM is the default context path for Local conversations, including exact-history and qualified overview paths and memory-adaptive resource accounting. A stabilization pass was integrated in December 2026:
- A refused context operation now reports which limit refused it.
- Memory is accounted one summary at a time rather than for a whole set at once.
- Summaries are generated in batches instead of after every tool step.

It was qualified on a real long-running Local conversation with exact history preserved. Summary generation remains a noticeable cost on local reasoning models: in that qualification it took about a third of turn time during long, tool-heavy work. One previously observed memory-allowance failure has not been reproduced and remains open. Resumable retrieval, L1 acceleration and broader structural scalability are still in qualification. Broader provider support and durable semantic Memory remain separate concerns.

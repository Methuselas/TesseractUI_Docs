# DataTypes: a common language for artifacts

[Architecture](Overview.md) · [Amiga inspiration](Amiga-Inspiration.md)

DataTypes adapt the AmigaOS idea of a shared file-format and artifact layer. Instead of implementing a separate PDF parser for chat, a file inspector and every Tool that needs to understand a document, a shared DataType can provide consistent, typed capabilities to all relevant consumers.

```mermaid
flowchart LR
    S[Source bytes] --> D[Detect type]
    D --> O[Opaque DataType object]
    O --> A[Query attributes]
    O --> M[Invoke supported methods]
    A --> R[Bounded structured information]
    M --> R
```

Recognition is based on content evidence, not merely file extensions. A DataType object exposes supported attributes and methods through an owned, bounded lifecycle. Consumers must handle unsupported formats, ambiguous recognition and unavailable capabilities explicitly.

The Host retains authorization, original-file integrity and reference ownership. Context Runtime retains admission and delivery authority. DataTypes themselves do not own conversations, filesystem grants or model processes. They are a distinct architectural category, not another Library or scheduler.

## Development coverage

Existing development slices include exact text and marked Unicode text; raster-image recognition and selected transformations; PDF text and bounded rendering; Office text extraction (OOXML and OpenDocument); archive metadata; audio metadata; and structured/source inspection. Coverage varies by format and operation. Metadata inspection is not the same as full decoding; text extraction is not equivalent to document editing; and recognition does not establish model support.

The design preserves original artifact identity and bytes even when a derived representation is selected for model delivery.

**Status:** object foundation and partial format/attachment integration implemented. Further qualification, richer operations and extension mechanisms are incomplete. The first Alpha requires dependable artifact workflows, not universal format support.

# DataTypes: a common language for files

[Architecture](../Overview.md) · [Components](Overview.md) · [Amiga inspiration](../Amiga-Inspiration.md)

On the Amiga, installing one DataType taught every program to open a new kind of picture. TesseractUI uses the same idea. One shared service understands file formats, and chat attachments, Tools and the file viewer all use it.

```mermaid
flowchart LR
    S[File] --> D[Detect from content]
    D --> O[DataType object]
    O --> A[Attributes<br/>size, pages, sheets]
    O --> M[Methods<br/>read, render, convert]
    A --> C[Chat, Tools, viewer]
    M --> C
```

Detection looks at the content, not only the file name. If the evidence is ambiguous or an operation is unsupported, the answer says so.

## What it can read today

| Kind | Formats | What you get |
| --- | --- | --- |
| Text and source | UTF-8, UTF-16 with a marker, structured data (JSON, JSON Lines, Jupyter notebooks, YAML, TOML, CSV, XML), source code | Exact text and structure; bounded JSON Pointer reads for JSON/JSON Lines/notebooks/YAML/TOML/CSV |
| Images | PNG, JPEG, GIF, BMP, TIFF, WebP | Facts, thumbnails, conversion to PNG or JPEG |
| PDF | Up to 1 GiB or 4,096 pages for review | Text by page range, page count and sizes, rendered pages (up to four in one image) or a zoomed region |
| Documents | Word (DOCX and legacy DOC), PowerPoint (PPTX and legacy PPT), OpenDocument, RTF | Text; structured paragraph and table blocks for DOCX and ODT, slide blocks for PPTX/ODP/legacy PPT, and paragraph blocks for legacy DOC and RTF |
| Spreadsheets | XLSX, XLS, ODS | Sheets, ranges and cell values, row searches, and XLSX/ODS creation and editing, including formulas |
| Databases | SQLite | Table metadata, typed row reads and non-destructive transactional edits to a new snapshot |
| Archives | ZIP, TAR, GZIP, 7z, RAR | Listing members, extracting all or selected ones, and ZIP/TAR/TAR.GZ/GZIP/7z creation |
| Audio | WAV, MP3, FLAC | Metadata, fixed convert/trim transforms through the supervised ffmpeg worker, and speech transcription through the speech service |
| Video | MP4, WebM | Fixed convert/trim transforms through the supervised ffmpeg worker, including audio extraction to WAV/MP3/FLAC, and speech transcription of the audio track |
| Changes | Git patches and diffs | Structured changes |

Legacy Word 97-2003 DOC and PowerPoint 97-2003 PPT files are read natively in-process. A chat attachment can be up to 25 MiB. Larger PDFs are reviewed where they are, without being attached.

### Documents

`read_document` returns the text of a PDF, DOCX, ODT, RTF, DOC, PPTX, ODP or PPT file a piece at a time: a PDF by page, the others by block or slide. A long file is continued from where the last answer stopped. It does not do OCR, so a scanned page has no text to give.

`edit_document` applies quote-anchored edits to DOCX, ODT, PPTX and ODP files: replace, delete, or insert paragraph, heading and table blocks beside a quote that occurs exactly once in body or slide paragraphs and table cells (missing or repeated quotes are refused with `missing_quote`/`ambiguous_quote`). Table cells take replace and delete only, and headers and footers are never anchors. In a presentation it can also add whole slides beside the quoted slide. Only the quoted text changes: formatting, links, drawings and untouched slides are preserved. It keeps a create-only sibling backup, refuses stale digests and foreign-editor locks and reopens the patched file to verify it. `create_document` builds a new minimal DOCX or ODT from typed paragraph, heading and table blocks, or a minimal PPTX or ODP presentation from typed slides whose inner blocks are paragraphs, headings and tables (nested slides are refused), saved create-only or kept in temporary storage behind a handle. It reopens the created package and verifies every block before returning it. Both are Host-custodied and screen model-supplied text through the credential floor.

`view_pdf` shows a PDF to a model that can see images: it reports the page count and sizes, then shows one page, a zoomed region, or up to four consecutive pages in one image. When the Owner provisions LibreOffice it does the same for Word, spreadsheet and presentation files, rendering them in memory under the same screening as `convert`.

`convert` also rewrites a text file as UTF-8, UTF-16LE or UTF-16BE, with a byte-order mark for UTF-16.

When the Owner provisions LibreOffice, `convert` renders a DOCX, XLSX, PPTX, ODT, ODS or ODP package, or a legacy DOC, XLS or PPT file, to PDF through the supervised render worker. Package text is credential-screened before launch; spreadsheet formula cells must carry a cached result (formulas without one are refused), and the worker fixes the engine profile to never recalculate on load so cached values render as stored. Legacy files are screened fail-closed with their native readers: macro/VBA storage, embedded OLE/ActiveX storages, Word fields, PowerPoint external-link markers, external/hyperlink XLS records, non-worksheet sheets and all XLS formulas are refused; password-protected, malformed or unsupported files are refused. The output PDF is re-identified by the Host and saved create-only or kept behind a Temp handle.

### Structured text

`read_structured` reads one bounded JSON value from a JSON, JSON Lines, Jupyter notebook, YAML, TOML or CSV source using an RFC 6901 JSON Pointer into the parsed value (empty selects the root; `~0` and `~1` escapes apply, and array indexes are zero-based without leading zeros). The selected value is returned as typed JSON when its serialization is at most 8192 bytes; longer values answer `too_large` and a missing path answers `missing_path`. Selected strings are screened through the credential floor. XML and source-code formats remain syntax-inspection only and answer `unsupported_type` for path reads.

### Archives

`list_archive` lists what is inside an archive (name, kind, size, and whether a member cannot be extracted) without writing anything. `extract_archive` can take only the members you name. `create_archive` builds a new ZIP, TAR, TAR.GZ, GZIP or 7z from existing workspace files with safe relative names, bounded entries and total size, and saves it create-only or behind a Temp handle. `extract_archive` uses Host-owned staging to validate the whole archive before publishing any file: ZIP/ZIP64, TAR, TAR.GZ, 7z and RAR are supported (plain GZIP yields one `content.bin`), with traversal, links, special files, duplicates, aliases, encrypted members, oversized expansion and protected names refused, and each published file written create-only through Workspace custody.

### Spreadsheets

An Agent can open a workbook as a workbook. `read_sheet` returns a chosen sheet and range, and `find_rows` returns the rows that match a condition. The Agent can ask for what it needs instead of filling its context with a whole file. `create_sheet` builds a new XLSX or ODS workbook from sparse text, number, true/false and formula cells, saved create-only or kept in temporary storage behind a handle; it is reopened to verify every sheet and cell, and model text is credential-screened. `edit_sheet` changes an existing XLSX or ODS workbook: values, formulas, clearing, bold, italic, six number formats (general, integer, decimal, thousands, percent, date), adding a sheet and renaming one. It patches only what changed, verifies the result by reopening it, keeps a backup and refuses stale or locked files.

**Formulas are stored, never calculated.** They are written in the usual `=SUM(B2:B9)` style, and formulas that reach outside the workbook are refused. After a value changes, formula results read as empty until a spreadsheet application calculates them; until then `convert` and `view_pdf` refuse the workbook. A sheet that other formulas refer to cannot be renamed, and there are no macros, charts or pivot tables. Raster image creation, transformation and conversion across PNG, JPEG, GIF, BMP, TIFF and WebP are wired end to end through the native raster operations and the `create_image` and `transform_image` tools.

[![An Agent answering a question from an Excel workbook](../../assets/screens/spreadsheet.webp)](../../assets/screens/spreadsheet.webp)

### PDFs

A long PDF is read in stages, up to four pages per turn. You can also mark a region of a page, which is useful for a chart, a table or a signature block.

When the Owner provisions PdfCraft, the read-only `pdf` tool covers fixed `info`, `text`, `check` and `audit` commands, and `pdf_edit` covers `render` (PNG, JPEG, TIFF; PAM is refused), `edit`, `combine`, `extract`, `split` and bounded `batch` commands. The Owner-provisioned CLI runs only inside the supervised render worker with process-tree custody, deadline and output-growth limits, observed version match and installed-licence checks. Inputs are strictly screened PDFs; model-supplied text and extracted/OCR text pass the credential floor; outputs are re-identified by the Host and kept create-only in the workspace or temporarily behind a handle. PAM render output remains unsupported because no qualified PAM image identity exists.

## What a DataType does not do

It does not grant access. The Host decides whether a file may be opened; the DataType explains what is inside. It does not change the original either: conversions are new files, and the original bytes stay as they were. Whether a *model* can see an image is a separate question that depends on the model.

## Next

Broader media formats, video frame catalogues and installable DataTypes are future work. A `.datatype` package is one of the six component kinds in the [SDK](../../sdk/Overview.md); it is checked and listed today but cannot run. The built-in format handlers are meant to be published through the SDK and leave the executable.

**Status:** implemented for the formats above. Structured spreadsheet reading, structured DOCX/ODT document blocks, structured PPTX/ODP presentation slide blocks, structured RTF paragraph blocks, and native legacy DOC/PPT reading are implemented. Native XLSX/ODS editing and creation are wired end-to-end through `edit_sheet` and `create_sheet`, including formulas and basic formats; document text reading (`read_document`), PDF and Office page viewing (`view_pdf`), text encoding conversion and archive listing (`list_archive`) are wired; native DOCX/ODT/PPTX/ODP quote-anchored editing and document/presentation creation (DOCX/ODT documents and PPTX/ODP slides) are wired through `edit_document` and `create_document`; package Office rendering to PDF (DOCX/XLSX/PPTX/ODT/ODS/ODP) and screened legacy DOC/XLS/PPT rendering to PDF are wired through `convert` and the supervised LibreOffice worker with pre-launch fail-closed screening and no-recalculation profile control; native raster create, transform and six-format encode/write are implemented through `create_image` and `transform_image`; supervised PdfCraft-backed PDF commands are wired through `pdf` and `pdf_edit`. Native SQLite snapshot reading (`read_sqlite`) and non-destructive transactional edits saved to a new file or Temp handle (`edit_sqlite`) are wired end to end; the source database is never replaced in place. Bounded archive creation and member extraction (`create_archive` and `extract_archive`) are wired over the native Archive Library and Host-owned staging/Workspace custody. Bounded structured path reads (`read_structured`) are wired through the structured handler and shared SDK `StructuredRequest` contract for JSON, JSON Lines, Jupyter notebooks, YAML, TOML and CSV. WAV/MP3/FLAC audio and MP4/WebM video transforms (`transform_media`: fixed convert or trim through the supervised ffmpeg worker, with observed version check and create-only/Temp output; video may also be converted to audio formats) and audio/video speech transcription (`transcribe_media`: ffmpeg decode to mono 16 kHz PCM handed to the Host speech worker) are wired end to end. A live installed-model smoke passed through the Host MediaBridge, supervised ffmpeg decode and Moonshine speech worker (`en:4`) with synthesized speech audio and a video carrying that audio track. Embedded offline OCR (`ocr`: `ocrs` 0.14.0 and `rten` 0.28.0 with vendored models over raster images and one PDF page, bounded and credential-screened) and media metadata and video frames (`inspect_media`: WAV/MP3/FLAC header facts and the supervised ffmpeg probe for MP4/WebM; `extract_frame`: one verified PNG vision image through the ffmpeg worker) are wired end to end. MP4 identification requires a supported ISO BMFF video brand; other `ftyp` media remain recognized-unsupported. JSON Lines (`.jsonl`) and Jupyter notebooks (`.ipynb`) are identified as structured text with bounded syntax inspection (record counts for JSON Lines; cell and code-cell counts for notebooks). Shared DataType operation values, including archive metadata values, structured path request values, structured document and presentation block values, document edit/create values, spreadsheet address/edit/create values (operation contract v10 adds typed sheet creation), raster create/transform values, SQLite typed read/edit values, and media transform/transcription values, are defined in the SDK contract and re-exported unchanged by the application.

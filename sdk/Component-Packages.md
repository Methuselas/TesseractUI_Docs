# Component packages

[SDK overview](Overview.md) · [Components](../architecture/components/Overview.md)

> **In development.** This page explains revision 1 of the format for readers. The complete specification will be published with the SDK.

A component is distributed as exactly one file. Inside, it is an ordinary ZIP archive with a manifest called `component.json` and, if the component has code, one WebAssembly component.

## The manifest

```json
{
  "format": "tesseract-component",
  "format_revision": 1,
  "family": "library",
  "publisher": "org.example",
  "name": "meter",
  "version": "0.1.0",
  "interface_version": "0.1.0",
  "summary": "Peak and RMS metering for sample buffers.",
  "provides": [{ "id": "org.example.meter", "version": "0.1.0" }],
  "requires": [{ "capability": "org.example.samples", "minimum_version": "1.2.0", "optional": false }],
  "payload": { "kind": "wasm-component", "entry": "payload/meter.wasm" },
  "entries": [{ "path": "payload/meter.wasm", "length": 1234, "sha256": "<64 lowercase hex>" }],
  "limits": { "max_memory_bytes": 16777216, "max_output_bytes": 65536, "max_invocation_ms": 1000 },
  "authority": [],
  "provenance": {
    "source": "https://example.org/meter",
    "license": "MIT OR Apache-2.0",
    "authors": ["Example Authors"]
  },
  "descriptor": { "library_id": "org.example.meter", "functions": [] }
}
```

| Member | Meaning |
| --- | --- |
| `family` | Library, DataType, Tool, Device or Commodity. It must match the file extension and the folder |
| `provides`, `requires` | Capabilities offered and needed, with versions |
| `entries` | Every other file in the package, with its exact size and SHA-256 |
| `limits` | What the component asks for. The Host may lower it |
| `authority` | What the component would like to be allowed, and why. It is shown to you and is never a grant |
| `provenance` | Source, licence and authors |
| `descriptor` | Details for the family, such as the functions of a Library or the file signatures of a DataType |

The schema is closed. An unknown, missing or duplicated member rejects the package. A typing mistake is therefore an error and not a silent surprise.

## Limits

| | Revision 1 |
| --- | --- |
| Package file | 32 MiB |
| Manifest | 64 KiB |
| Files inside | 256 |
| Everything unpacked | 64 MiB |

## What each family has to provide

- **Library:** its functions, each with an input, an output, an action class and the permissions it needs.
- **DataType:** at least one content signature. A file extension alone is not enough evidence.
- **Tool:** a closed input schema and the Library function it calls. A Tool contains no code of its own.
- **Device:** the outside system it speaks to and the operations it supports.
- **Commodity:** a named area and the capabilities it brings together. It contains no code either.

## From file to use

1. At startup TesseractUI looks in the component folders.
2. It reads each file once, checks it, and records the digest of exactly those bytes.
3. A valid package is listed. A faulty one stays inactive, with a message that names the broken rule.
4. A missing dependency, or a conflict with another package, is reported.
5. Nothing runs until it has been enabled and allowed.

Changing one byte makes it a different package, which is checked again.

**Status:** format revision 1 is accepted. Today only Devices can be loaded and run.

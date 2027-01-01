# The TesseractUI SDK

[Home](../README.md) · [Components](../architecture/components/Overview.md) · [Package format](Component-Packages.md) · [Roadmap](../ROADMAP.md)

> **In development.** The SDK exists and TesseractUI uses its contracts, but it has not been published. There is nothing to download yet.

The SDK is for building parts of TesseractUI without having the application's source. The goal can be said in three words:

> **Download. Drop. Restart.**

One component is one file. You copy it into the right folder and restart TesseractUI. There is no installer, no registration step and no package manager.

## Where this is going: everything becomes a component

Today most Devices, Libraries, Tools, DataTypes and Commodities are compiled into the application. The goal is that every one of TesseractUI's own components is published through the SDK as a file of its own and removed from the main executable.

Updating the Git Library or changing a Device will then mean dragging the new file over the old one and reloading the application. The new one is running, and the rest of TesseractUI has not been touched. You will not have to wait for a complete new release because one part has improved.

**WebAssembly** is what makes this practical. A component compiled to WebAssembly is one portable file, it runs in a sandbox instead of inside the application's own memory, and it can only use what the Host hands to it. That is also why a replacement can be tried without putting the rest of the application at risk.

The trusted core stays in the executable and stays native: the Host, Exec, permissions, stored data and custody, the adapters, the handlers and the runtimes.

*Most of this is still ahead. Today two kinds of package do something: Devices run, and Tool packages can be switched on to give a built-in function a new name and a narrower set of arguments. Library and DataType packages have passed their loading and safety proof but cannot yet be switched on in the application.*

## What you will be able to build

Six kinds of component. Tools are the furthest along: a Tool package can be built with the SDK, dropped in, switched on and called by a model. It can only point at a built-in Library, and it is switched on through the application's API because there is no screen for it yet.

| Kind | File | Goes in | Example | Today |
| --- | --- | --- | --- | --- |
| [Library](../architecture/components/Libraries.md) | `.library` | `LIBS:` | Audio metering | Package is checked and listed; cannot run |
| [DataType](../architecture/components/DataTypes.md) | `.datatype` | `DATATYPES:` | A reader for a CAD format | Package is checked and listed; cannot run |
| [Tool](../architecture/components/Tools.md) | `.tool` | `TOOLS:` | A command that calls a Library function | Works for built-in Library functions; switched on through the API |
| [Device](../architecture/components/Devices.md) | `.device` | `DEVS:` | Support for another model server | Runs when you select it; support not finished |
| [Commodity](../architecture/components/Commodities.md) | `.commodity` | `COMMODITIES:` | A named set of related capabilities | Package is checked and listed; not composed |
| [Plain Agent Skill](../architecture/components/Skills.md) | A folder with `SKILL.md` | `SKILLS:` | A code-review method | Skill folders work today |

Names such as `LIBS:` are *Assigns*, logical names for folders.

A **plain Agent Skill** is knowledge, not a program: packaging one grants it nothing. It stays an ordinary folder with a `SKILL.md`, the one exception to "one component is one file". **SkillForge skillsets** are different. They are built with PASS and distributed by SkillForge; TesseractUI uses them, and the SDK does not build them.

## What is in it

| Part | Version | Purpose |
| --- | --- | --- |
| `tesseract-sdk-contract` | 0.8.0 | The shared types: function definitions, result meanings, versions, packages for format revisions 1 and 2, structured document/presentation operation values, spreadsheet address, create and edit operation values (including formulas, basic cell formats and adding or renaming sheets), and raster create/transform operation values. It has no dependencies |
| `tesseract-device-pack` | 0.4.0 | Turns a compiled Device into one `.device` file |
| `tesseract-tool-pack` | 0.1.1 | Checks a Tool manifest and builds one `.tool` file |
| `tesseract-sdk-device` | 0.4.0 | Rust bindings for writing Device 0.1 and 0.2 components |
| `tesseract-sdk-protocol` | 0.2.1 | Bounded provider wire codecs: framing, OpenAI and Anthropic Messages request/stream types, JSON-RPC helpers and the Claude Code stream-json codec. Pure and authority-free |
| `tesseract-sdk-library` | 0.1.0 | Rust bindings for writing a Library |
| `tesseract-sdk-datatype` | 0.1.0 | Rust bindings for writing a DataType |
| `tesseract:device@0.1.0` | 0.1.0 | The Device interface, written in WIT |
| `tesseract:device@0.2.0` | 0.2.0 | The Device interface with endpoints, model control and Host-mediated process profiles |
| `tesseract:library@0.2.0` | 0.2.0 | The Library guest interface, written in WIT |
| `tesseract:datatype@0.2.0` | 0.2.0 | The DataType guest interface, written in WIT |
| Fixtures | | Echo Library/DataType and echo/hostile Device guests, echo and repository-history Tools, a Claude CLI qualification guest and an independent consumer, for testing |

## Portable and contained

Components with code are **WebAssembly components**. The same file is meant to work wherever TesseractUI does. Native programs are never accepted.

```mermaid
flowchart LR
    F[One file] --> V[Verify<br/>format, sizes, SHA-256]
    V --> P[Prepared, not running]
    P --> O[You select it]
    O --> S[Sandbox<br/>fresh memory for each call]
    S -->|asks| H[Host]
    H -->|allows or refuses| X[Outside world]
```

- **A closed set of imports.** A Device receives only Host-mediated facilities: send an HTTP request to an endpoint you configured, open a named process profile the Host configured, emit output, and ask whether it has been cancelled. It gets no files, sockets, programs, environment, clock or random numbers directly.
- **A fresh start for every call.** Nothing is left over from the last one.
- **Limits** on memory, time and output.
- **A request is not a grant.** A package can say what it would like and why. Only you can allow it.
- **No silent takeovers.** You replace a component by replacing its file, on purpose. A package cannot push aside a part that is still built in, and if two packages claim the same thing, that is reported as a conflict, and neither wins by accident.
- **Nothing runs while it is being discovered.** Finding a file is not the same as trusting it.

## What a Device looks like

A Device implements `describe`, `discover`, `activate`, `validate` and `infer`; Device 0.2 also adds Host-authorized control observation/load/unload. It translates between TesseractUI's requests and the format of one outside system. The Host keeps everything else: identity, history, scheduling and permission.

Two rules from the contract show its character:

- **Never invent a list.** Models and options are what the provider reports. If they cannot be discovered, say so.
- **Report counters only as they were received.** If the provider did not report its token use, it is *unknown*. It is not zero.

Strata and Flyx support is built as packaged Devices and is the first practical test of the contract.

## Progress

| Step | What it covers | State |
| --- | --- | --- |
| SDK-01 | Public contract, separate from the application | Accepted |
| SDK-02 | Single-file package format | Accepted |
| SDK-03 | Loading and running components safely | Accepted for Devices, Libraries and DataTypes. Switching Libraries and DataTypes on belongs to SDK-04 |
| SDK-04 | Managing components: enabling, dependencies, conflicts | Started. Tool packages can be switched on, replaced, rolled back and removed; other kinds cannot yet |
| SDK-05 | Reference components, including an audio DataType | Not started |
| SDK-06 | Contributor kit | Started. Packaging helpers for Devices and Tools, and a Device authoring guide |
| SDK-07 | A Local Agent contributing a component on its own | Not started |
| SDK-08 | Separating the built-in parts into individual components | Not started |
| SDK-09 | Complete integrated qualification | Not started |
| SDK-10 | Long-running managed components | Not started |
| SDK-11 | Distribution and public release | Not started |

SDK-07 is a favourite of ours. A Local model on an ordinary computer should be able to write a useful component from the public contract alone.

## Licensing

The contracts are licensed under MIT or Apache-2.0, at your choice, so that a component can carry the licence its author prefers. The specifications are CC BY 4.0.

**Status:** version 0.8.0, unreleased. Contracts may still change before publication.

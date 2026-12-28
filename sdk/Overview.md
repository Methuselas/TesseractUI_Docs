# The TesseractUI SDK

[Home](../README.md) · [Components](../architecture/components/Overview.md) · [Package format](Component-Packages.md) · [Roadmap](../ROADMAP.md)

> **In development.** The SDK exists and TesseractUI uses its contracts, but it has not been published. There is nothing to download yet.

The SDK is for building parts of TesseractUI without having the application's source. The goal can be said in three words:

> **Download. Drop. Restart.**

One component is one file. You copy it into the right folder and restart TesseractUI. There is no installer, no registration step and no package manager.

## Where this is going: everything becomes a component

Today most Devices, Libraries, Tools and DataTypes are compiled into the application. Over time, each of them will become a component file of its own.

Updating the Git Library or changing a Device will then mean dragging the new file over the old one and reloading the application. The new one is running, and the rest of TesseractUI has not been touched. You will not have to wait for a complete new release because one part has improved.

**WebAssembly** is what makes this practical. A component compiled to WebAssembly is one portable file, it runs in a sandbox instead of inside the application's own memory, and it can only use what the Host hands to it. That is also why a replacement can be tried without putting the rest of the application at risk.

The core stays where it is: the Host, Exec and everything that decides about permission.

*This is planned. At present only Devices can run as packages, and that support is not finished.*

## What you will be able to build

| Kind | File | Goes in | Example |
| --- | --- | --- | --- |
| [Library](../architecture/components/Libraries.md) | `.library` | `LIBS:` | Audio metering |
| [DataType](../architecture/components/DataTypes.md) | `.datatype` | `DATATYPES:` | A reader for a CAD format |
| [Tool](../architecture/components/Tools.md) | `.tool` | `TOOLS:` | A command that calls a Library function |
| [Device](../architecture/components/Devices.md) | `.device` | `DEVS:` | Support for another model server |
| [Commodity](../architecture/components/Commodities.md) | `.commodity` | `COMMODITIES:` | A named set of related capabilities |

Names such as `LIBS:` are *Assigns*, logical names for folders. [Skills](../architecture/components/Skills.md) are not SDK components. They are knowledge, not programs.

## What is in it

| Part | Version | Purpose |
| --- | --- | --- |
| `tesseract-sdk-contract` | 0.6.0 | The shared types: function definitions, result meanings, versions and packages, for package format revisions 1 and 2. It has no dependencies |
| `tesseract-sdk-device` | 0.3.0 | Rust bindings for writing a Device |
| `tesseract-device-pack` | 0.3.3 | Turns a compiled Device into one `.device` file |
| `tesseract:device@0.1.0` | 0.1.0 | The Device interface, written in WIT |
| Fixtures | | An echo Device, a deliberately hostile Device and an independent consumer, for testing |
| --- | --- | --- |
| `tesseract-sdk-contract` | 0.5.0 | The shared types: function definitions, result meanings, versions and packages. It has no dependencies |
| `tesseract-sdk-device` | 0.3.0 | Rust bindings for writing a Device |
| `tesseract-device-pack` | 0.3.2 | Turns a compiled Device into one `.device` file |
| `tesseract:device@0.1.0` | 0.1.0 | The Device interface, written in WIT |
| Fixtures | | An echo Device, a deliberately hostile Device and an independent consumer, for testing |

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

- **A closed set of imports.** A Device receives three things from the Host: send an HTTP request to an endpoint you configured, emit output, and ask whether it has been cancelled. It gets no files, sockets, programs, environment, clock or random numbers.
- **A fresh start for every call.** Nothing is left over from the last one.
- **Limits** on memory, time and output.
- **A request is not a grant.** A package can say what it would like and why. Only you can allow it.
- **No silent takeovers.** You replace a component by replacing its file, on purpose. A package cannot push aside a part that is still built in, and if two packages claim the same thing, that is reported as a conflict, and neither wins by accident.
- **Nothing runs while it is being discovered.** Finding a file is not the same as trusting it.

## What a Device looks like

A Device implements five functions: `describe`, `discover`, `activate`, `validate` and `infer`. It translates between TesseractUI's requests and the format of one outside system. The Host keeps everything else: identity, history, scheduling and permission.

Two rules from the contract show its character:

- **Never invent a list.** Models and options are what the provider reports. If they cannot be discovered, say so.
- **Report counters only as they were received.** If the provider did not report its token use, it is *unknown*. It is not zero.

[Strata](../architecture/inference/Model-Runtime.md) support is built as a packaged Device and is the first practical test of the contract.

## Progress

| Step | What it covers | State |
| --- | --- | --- |
| SDK-01 | Public contract, separate from the application | Accepted |
| SDK-02 | Single-file package format | Accepted |
| SDK-03 | Loading and running components safely | Devices work. The application reads package revisions 1 and 2 for all five families; Library and DataType guest interfaces are next. Not yet accepted |
| SDK-04 | Managing components: enabling, dependencies, conflicts | Not started |
| SDK-05 | Reference components, including an audio DataType | Not started |
| SDK-06 | Contributor kit | Not started |
| SDK-07 | A Local Agent contributing a component on its own | Not started |
| SDK-08 | Separating the built-in parts into individual components | Not started |
| SDK-09 | Complete integrated qualification | Not started |
| SDK-10 | Long-running managed components | Not started |
| SDK-11 | Distribution and public release | Not started |
| --- | --- | --- |
| SDK-01 | Public contract, separate from the application | Accepted |
| SDK-02 | Single-file package format | Accepted |
| SDK-03 | Loading and running components safely | Devices work; not yet accepted |
| SDK-04 | Managing components: enabling, dependencies, conflicts | Not started |
| SDK-05 | Reference components, including an audio DataType | Not started |
| SDK-06 | Contributor kit | Not started |
| SDK-07 | A Local Agent contributing a component on its own | Not started |
| SDK-08 | Separating the built-in parts into individual components | Not started |
| SDK-09 | Complete integrated qualification | Not started |
| SDK-10 | Long-running managed components | Not started |
| SDK-11 | Distribution and public release | Not started |

SDK-07 is a favourite of ours. A Local model on an ordinary computer should be able to write a useful component from the public contract alone.

## Licensing

The contracts are licensed under MIT or Apache-2.0, at your choice, so that a component can carry the licence its author prefers. The specifications are CC BY 4.0.

**Status:** version 0.6.0, unreleased. Contracts may still change before publication.

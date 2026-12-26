# Amiga inspiration

[Home](../README.md) · [Runtime architecture](Overview.md)

TesseractUI draws inspiration from AmigaOS because it provides a useful vocabulary for separating application identity, execution, shared functionality, device I/O, resource ownership and presentation. The goal is not to reproduce an Amiga API or emulate an operating system, but to bring those architectural ideas to the problem of AI software.

| Amiga concept | TesseractUI adaptation |
| --- | --- |
| Exec | Domain-neutral execution mechanics |
| Tasks, signals, messages and ports | Real schedulable work, event waits and typed communication |
| Libraries | Versioned, reusable executable capabilities |
| Devices | Specialized backend and external-system interfaces |
| Resources | Explicit ownership and leasing of limited resources |
| Assigns and handlers | Stable logical identities with endpoint behavior |
| Commodities | Named utility domains assembled through Host-managed components |
| DataTypes | A common object and capability interface for artifacts and file formats |
| Application identity | Durable Agents above the scheduler |
| Intuition / Workbench | Presentation separated from runtime authority |

Consider an AI waiting for a file operation to finish. A prose instruction might tell a model to keep checking for completion, consuming inference time to simulate waiting. A runtime can instead represent a waiting task, receive a completion event and wake the appropriate work. The model is needed for interpretation and reasoning, not for emulating the wait mechanism.

The same principle applies to permission checks, persistent records, resource reservations and format recognition. Build the mechanism once in software, and expose a well-defined interface wherever it is useful.

TesseractUI's Commodities are a modern adaptation, not a reproduction of Amiga broker/control-port machinery. DataTypes likewise adopt the conceptual object lifecycle rather than the original binary interface. The project favors clear ownership boundaries over literal historical fidelity.

## Drop it in and restart

Many people remember installing something on an Amiga by dragging a file into `LIBS:` or `DEVS:`. The [SDK](../sdk/Overview.md) aims for the same experience. One component is one file, it goes in the right place, and it is there after a restart. What is new is that the file is checked, runs in a sandbox and can do nothing that you have not allowed.

[Exec](Exec.md) · [Commodities](components/Commodities.md) · [Libraries](components/Libraries.md) · [Devices](components/Devices.md) · [DataTypes](components/DataTypes.md)

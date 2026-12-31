# Unified Memory

[Architecture](../Overview.md) · [AAA](../AAA/Overview.md) · [Virtual Context Management](Virtual-Context-Management.md)

> **In design.** Long-term Memory is not available in TesseractUI.

Memory is for what should outlast a conversation. It is easy to confuse with three neighbours, so each has a clear job:

| Part | Question | State |
| --- | --- | --- |
| Exact history | What was said and done? | Implemented |
| [VCM](Virtual-Context-Management.md) | What should the model see right now? | Implemented |
| [DLPFC](DLPFC.md) | What am I doing, and what is left? | Implemented |
| **Memory** | What is worth keeping after this chat? | Design |

## One system, three owners

The current draft has one store, one search and one place to manage everything. Each memory has exactly one owner:

| Owner | Learns about | Example |
| --- | --- | --- |
| [Skill](../components/Skills.md) | A craft | "Check that an exception applies before relying on it." |
| [Archetype](../AAA/Archetypes.md) | A role | "Check the difference before accepting a report." |
| [Avatar](../AAA/Avatars.md) | People, and itself | "This person prefers short, plain answers." |

An Agent is not a fourth owner. What an Agent needs to remember is the work in front of it, and that belongs to the conversation.

Memory belongs to the Skill, role or Avatar, and not to the model. Changing the model loses nothing.

## Principles

- **Reference, never instruction.** Your words, and the current state of the files, outrank anything remembered.
- **No permission.** A memory cannot allow an action.
- **No crossing over.** One Avatar's memories are not visible to another. Private or confidential material does not turn into shared role knowledge.
- **Nothing saves itself.** A web page, file or Tool result cannot write itself into Memory.
- **Yours to see and delete.** With one switch for the whole feature.

## Order

Skill lessons, read-only, would come first, because nothing has to be written. Archetype Memory would follow. Avatar Memory comes last, because it needs privacy protection, a reliable way of knowing whom a memory is about, and rules on what must never be stored.

**Status:** draft design. No date, and no implementation yet.

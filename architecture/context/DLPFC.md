# DLPFC: an always-on work record

[Architecture](../Overview.md) · [Virtual Context Management](Virtual-Context-Management.md) · [Objectives](Objectives.md) · [Memory](Memory.md)

> **Not implemented.** The DLPFC is in the design document phase. This page describes an intention, and details will change.

The dorsolateral prefrontal cortex is the part of the brain associated with working memory and with keeping a plan in mind. The DLPFC runtime is named after it, because it is meant to do the same job for an Agent: **know what I am doing, why, and what is left.**

## The problem

Models lose their place. They read the same file three times, return to an approach that has already failed, or answer a side question and never come back. A bigger context window does not solve this. The information is often still there, and nothing points to it.

## The idea

The model does the thinking. TesseractUI keeps the place.

```mermaid
flowchart LR
    A[Agent works] --> R[DLPFC runtime<br/>keeps the work record]
    R --> N{Lost or repeating?}
    N -->|no| Q[Stay silent]
    N -->|yes| C[Short reminder<br/>through Context Runtime]
    C --> A
```

Every Agent would have one record for each conversation:

- the request, its constraints, and what counts as done
- the plan, the current task and what remains
- the current activity, with one line on *what I am trying to find out*
- decisions, and parts already proven to work
- approaches that failed, with the reason
- work set aside for a side question
- whether each fact was observed, stated by the model, or unknown

For example:

> You have read this unchanged file three times. You were checking whether the reservation stays active during publication.

## How it would behave

- **It grounds and does not override.** The model keeps every judgement. The DLPFC gets no permissions and cannot overrule you.
- **Silence is normal.** It speaks only if a reminder is needed, true and useful. If a reminder changes nothing, it does not repeat it.
- **Three times is the signal.** A third identical read earns a reminder, not a ban. Running a test again after a change is not repetition.
- **It returns to the last valid state,** not simply to the latest message.
- **Rules can hold an action.** An action that would break a rule you set could be held until you answer. Silence never counts as approval.

## Where it fits

| Part | Question it answers |
| --- | --- |
| History | What was said and done? |
| [VCM](Virtual-Context-Management.md) | What should the model see right now? |
| **DLPFC** | What am I doing, and what is left? |
| [Memory](Memory.md) | What should outlast this chat? |

If you have marked an [Objective, Constraint or Correction](Objectives.md), that stays authoritative. The DLPFC points to it and keeps no competing copy.

It is not part of [Teams](../Teams.md), although "a team of one, with a plan and a task list" is a fair way to picture it. It would run for every Agent, in an ordinary chat, a project or a Team. It uses no second model.

In component terms, it is a runtime with a small Library in front ("here is what I am doing now" and "where was I?"). [Exec](../Exec.md) owns the place where the record lives, and Context Runtime decides whether a reminder fits.

## What you would control

- One setting for the application: **Off**, **Silent** (keep the record and log what it would have said) or **On**. It would start on Silent.
- A panel beside the chat that shows the job, the plan and anything set aside, where you can correct it.
- The record would survive a restart and be deleted with its conversation.

## Open questions

The benefit has not been demonstrated yet. The application can see that a file was read three times, but it cannot tell that a train of thought has drifted unless it breaks something on record. Providers also differ in what they let the application see and when a reminder can be delivered.

**Status:** design documents only. No code, and no date.

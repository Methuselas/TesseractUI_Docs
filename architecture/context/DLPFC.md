# DLPFC: an always-on work record

[Architecture](../Overview.md) · [Virtual Context Management](Virtual-Context-Management.md) · [Objectives](Objectives.md) · [Memory](Memory.md)

> **Confirmed working in development builds.** In use, it has pulled a Local Qwen4 model out of a Tool loop: after three or four tries it sent the model a context message, and the loop ended.

The dorsolateral prefrontal cortex is the part of the brain associated with working memory and with keeping a plan in mind. The DLPFC runtime is named after it, because it does the same job for an Agent: **know what I am doing, why, and what is left.**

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

For each conversation, the record holds:

- the request, and your newest message
- what the Agent is doing now
- the plan and the current task
- the activity of the turn: which Tools ran and how they turned out

The record keeps references and outcomes. It does not copy the content of your messages or files. The model can add short notes, such as a decision or an approach it has ruled out. Each note points to exact messages or Tool results, including failed calls, which the model can open again with `recall_conversation`. Notes belong to the job where they were recorded: starting or resuming a job shows only that job's notes in the work-state note, while the full record still lists older notes with their job marked.

## How it behaves

- **Silence is normal.** It speaks only when work is repeating itself.
- **Twice earns a warning, three times a block.** A step that has already run since the last change, and answered the same, gets a warning the second time. The third time it is stopped before it runs, and the model receives a short brief: the job, the step, why repeating it is no use and what is already done.
- **Then it starts over, once.** If the model loops again, the step is restarted from that brief. A loop after that ends the turn and says where it got stuck.
- **A change resets the count.** Running a test again after editing the code is not repetition. Watching a long-running command is exempt.

## Where it fits

| Part | Question it answers |
| --- | --- |
| History | What was said and done? |
| [VCM](Virtual-Context-Management.md) | What should the model see right now? |
| **DLPFC** | What am I doing, and what is left? |
| [Memory](Memory.md) | What should outlast this chat? |

If you have marked an [Objective, Constraint or Correction](Objectives.md), that stays authoritative. The DLPFC points to it and keeps no competing copy.

It is not part of [Teams](../Teams.md). It works in an ordinary chat, a project or a Team, and uses no second model. [Exec](../Exec.md) owns the place where the work runs, and Context Runtime decides what reaches the model.

## What you control

- One setting for the application, under the Model settings: **Off**, **Silent** or **On**. Silent is the default: the record is kept and the model is told nothing.
- In **On** mode the model also receives its work tools, the state of the record and the reminders, plus a compact note with the current Plan, Burndown and Tasks state for the chat or Team (at most 2 KiB).
- **Rules come from you.** The model can record a simple rule (for a file change, command or web call) only when you state it in your own message. A call that would break a recorded rule is held for your decision; text from files, tool results or the model never creates a rule.
- The **Work** view in a chat shows the record. It is read-only.
- The record survives a restart and is deleted with its conversation.

## Open questions

The application can see that a step is repeating, but it cannot tell that a train of thought has drifted unless it breaks something on record. Providers also differ in what they let the application see and when a reminder can be delivered.

**Status:** confirmed working in development builds, including Owner-stated rules and job-scoped notes. Silent by default.

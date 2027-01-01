# Teams: durable collaborative workspaces

[Architecture](Overview.md) · [Exec](Exec.md) · [Archetypes](AAA/Archetypes.md)

A Team is a place where several Agents work on one goal and the work outlives any of their sessions. It has members, a plan, a shared folder, messages and a history.

A group of models that chat with each other can *talk* about finishing a task. In a Team, a task is a record with an owner, a state and a result.

```mermaid
flowchart TD
    O[You] --> T[Team]
    T --> LD[Lead]
    T --> M1[Member<br/>Agent · Model · Archetype]
    T --> M2[Member<br/>Agent · Model · Archetype]
    T --> W[Work items]
    T --> R[Group Chat]
    T --> S[Steward<br/>deterministic software]
    LD -->|plans and assigns| W
    M1 -->|claim, work, report| W
    M2 -->|claim, work, report| W
    S -.->|briefs, delegated assignment| LD
```

## Members

Each member has a place in the Team, with an Agent, a Model and, if you like, an [Archetype](AAA/Archetypes.md) of its own. The same Agent can hold several places: one Local coding Agent could be both Software Engineering and Code Reviewer, with a separate conversation for each. Removed members can come back.

The **Lead** plans and hands out work. The Lead can be a member, or you.

Member chats can be laid side by side or in a grid. Team views are reached from one compact picker: Team, Work, Steward and Settings. Views you have opened stay mounted while you look at another one, so drafts and scroll positions are not lost.

## Work

- **Work items** have dependencies, an owner, a state and a result. They are shown on the task board, in a list and in the plan state shown to members.
- **A new assignment starts clean.** The member begins with the assignment rather than with everything it did before. The full history is kept.
- **A failed, interrupted or cancelled run is recorded, not hidden.** A failed item keeps its reason and can be run again. The Lead can retry ordinary failures up to three times; provider quota failures keep their own budget instead of using up those retries. You can override a failed, recovery-gated, exhausted or cancelled item, and the override is recorded with its reason and actor. Cancelled work can be reopened only by you: work that ran before returns to the queue, and work that never ran becomes ready to assign again. A run that began and was lost needs an explicit recovery decision before it can run again.
- **Returned work stays visible.** When the Lead sends work back with a reason, the item returns to the queue and keeps a visible return badge and reason in Team reads, the task board, the item detail, the per-turn plan state and the Steward brief. It still counts as open work, and the next worker sees the reason and the old changes are kept.
- **Instructions can be changed in place.** The Lead can amend a live item's title, scope, done condition or exclusions without creating a duplicate item. This is recorded in the item's history, and the next assignment or new run receives the current instructions. It works while the item is queued, returned or waiting for a check. A running item can only be amended together with a steering message.
- **Steering reaches running work.** The Lead can send a steering message to a running member. A Local model takes it at its next safe point. A provider Engine that cannot accept input mid-turn does not lose the hint: it is queued in the member's Team mail, and the Lead is told that delivery is queued rather than immediate.
- **Suspend** lets running work finish and starts nothing new.
- **Restarts are survivable.** Closing the application does not throw away the Team's plan or its open work.
- **No progress means stop.** A Team that keeps going without getting anywhere is halted for your attention.

[![Team task board with one item running and three finished](../assets/screens/team-tasks.webp)](../assets/screens/team-tasks.webp)

The task board has three equal columns, each showing one part of the work at a glance:

- **Planned** - work that is ready, waiting for other work, or returned for another pass.
- **In progress** - **Assigned** stacked over **Running**.
- **Attention** - **Waiting for a check** stacked over **Needs you**, where failures, recovery decisions and other stuck work appear.

Finished work moves off the main board into a **Finished** drawer. The list layout gives the same information in a table. A compact Burndown summary on the board shows how many obligations are open and how many are settled. Dropping a card asks for the ordinary Team operation that would move it; it never edits a status directly.

## Burndown List

The Burndown List records what the Team still owes before it can close, separately from whether a work item finished. Finishing a run does not close an obligation; a person must settle it.

- **Kinds.** Defect, review finding, acceptance gate, architecture and carry forward. Each has a severity: blocker, high, medium or low.
- **Required gates.** An obligation can be marked as required before the Team can close. A member who did something else must verify an obligation marked for independent verification; being you does not prove who did the work.
- **States.** Open, in progress, blocked, waiting for verification, verified, accepted by you, deferred and waived. Every change records who acted, the reason and any evidence.
- **History and chart.** Each obligation keeps its full transition history, and the chart shows how many obligations were outstanding over time.
- **Actions.** You can add an obligation, start it, mark it blocked or ready to be checked, verify it with evidence, accept it as the Owner, send it back, defer it to a named successor or waive it. Members and the Lead can open acceptance gates as they work.
- **Closing check.** The view asks the Host whether any obligation still prevents closing the Team.
- **Not yet built.** The list shows obligations, their history, evidence and work counts, but it does not yet draw a dependency graph or give every obligation a direct link to a work item. Those remain on the end-of-program list.

## The plan

The Team Lead can keep a plan. It names a destination and a scope, records what was deliberately left out, and keeps the questions on the way to it as decisions.

- Each decision shows whether it can be decided now, waits for another decision, is under investigation, or is yours to make.
- A decision has proposals, answers, evidence, replaces/replaced-by links, and links to work that investigates it or follows it.
- An answer is never edited: to change a decision, ask it again as a replacement. Decisions that relied on the old answer show that they need another look.
- A decision starts, assigns and cancels no work by itself. The Lead adds and links work explicitly.
- Plan notes recorded when the plan was opened are shown as recorded notes, not as still-open questions; the decisions list is the live picture of what is settled.
- Answers and newly ready linked items reach the Lead through the Steward brief.

## Team mail

Members can send each other Team mail and mark it read. Mail is queued: it does not start the recipient's turn by itself. The Steward brief shows the Lead unread Team mail with sender and preview, and a Team result update also mentions unread mail waiting. The recipient reads it with the Team tools and acknowledges it when done.

## The Steward

The Steward is deterministic Team software, not another Agent, another model or a second scheduler. It calls no model. Its purpose is to keep the Lead's bookkeeping and to move ready work without spending the Lead's attention or context on routine checking.

It keeps only its own bookkeeping in a small state file: jobs, delegations, the latest brief and a bounded action audit. Plans, work items, claims, decisions, Burndown items and mail remain in the Team store, which is always the authority. The Steward never invents scope, acceptance, retries, permissions or Owner gates; it never marks work accepted or verified and never changes a plan by itself.

### Starting a job

A current Lead starts or continues a job with the Team tools, or you use the Team command. One structured Lead payload can carry:

- the **plan** (destination, scope, optional unspecified and left-out notes), or a reference to the Team's existing open plan;
- **decisions** with their questions, approaches, Owner requirement and ordering;
- **work items** with dependencies, scope, done conditions and exclusions;
- **Burndown items** with kind, severity, required gate, independent verification, responsible member and optional work item reference.

The payload is validated before anything is written. A dry-run option returns all validation errors at once, naming the offending key or value and the accepted form, so one pass is enough to fix the request. A call with no payload reports what is missing without pinning the job id; a job that has not materialized can be retried with a corrected payload. Once materialized, retrying the same job and payload is safe and creates nothing twice.

A materialized job can also be extended under the same job id by sending only additions: new work items, Burndown items or decisions. Entries already recorded keep their old content; changing or removing an existing key is refused as a conflict. A work item's dependencies may name keys in the payload or existing Team work-item ids. A stale Team generation, a different objective or a different plan conflict is refused with an explanation. Every write goes through the ordinary Team rules with stable identities.

### Delegation

The Steward only assigns work under an explicit, recorded, revocable `assign_ready` delegation from the current Lead or from you. A delegation can be limited to one job, to named members, or both.

While the member Lead is busy, an active delegation lets the Steward assign ready, unassigned work to an idle allowed member. It uses the ordinary Team admission, claim and Host delivery path, and the assignment is attributed as `Steward (delegated)`. The audit records the delegation and outcome.

The Steward respects Team halt and suspension, dependencies, member availability and the kernel's admission rules. It never retries failed or recovery-gated work, settles results, accepts work, opens gates or changes permissions. Revoking a delegation stops future Steward assignments; work already claimed stays normal Team state. A revoked delegation id cannot be reused.

### The brief

While a Team has Steward bookkeeping, the Steward watches durable Team state and builds one compact brief for the Lead. It covers:

- ready unassigned work, and why ready work was left unassigned (no active delegation, no idle member, or a delegation restricted to another job or member);
- work in progress, with the member, item title and job;
- idle members;
- items waiting for a check;
- returned items with their reason;
- blocked dependencies named by item title and state, not raw ids;
- failed and recoverable items, open gates and pending approvals;
- plan decisions with their answers and linked or ready items;
- unread Team mail with sender and preview;
- active jobs and delegations, and delegated dispatch failures.

A brief is delivered as an ordinary Team wake in the Lead's own Team conversation when its content changes. It is skipped while the Lead is busy and while an earlier brief is still waiting, so unchanged or repeated state never piles up duplicate wakes. After the Lead has read it, newer state produces one new brief. Answers to plan decisions, new unread mail and changes in work state all change the brief and wake the Lead.

### The Steward view

The Steward view is read-only. It shows jobs with their status, objective, missing setup, last error and retry hint; delegations with scope, job/member restrictions and revocation; the latest delivered brief with its counts and text; and recent Steward actions. It has no controls that change Team state — the Steward acts only from a recorded Lead/Owner payload or delegation. Jobs are started from the Lead's Team tools or the Owner API.

### Boundaries

The Steward is evidence and routine movement, not judgment:

- it cannot widen or invent scope, change dependencies or start work outside a payload;
- it cannot accept or verify work, settle reviews or decide Owner gates;
- it cannot grant itself or anyone permissions;
- it does not replace Exec scheduling, the Team kernel or the Workbench.

## Group Chat

The Team has a room in which you and all the members can talk. Each member takes its turn and sees what the others have said.

Group Chat works, but it is slow with Local models: members answer one at a time, and a different model may have to load for each answer. It has not been fully tested with every combination of models yet.

[![Group Chat in which two members on different Local models answer the same question](../assets/screens/team-group-chat.webp)](../assets/screens/team-group-chat.webp)

## One graphics card, several models

On a normal PC, two Local models often do not fit in graphics memory together. TesseractUI uses its ordinary Local model switching and residency path for Teams rather than a separate Team-only swap mechanism.

A Team can take turns on one card using one shared llama-swap endpoint that lists both models, or one Host-managed Flyx or Strata server whose profiles name the served model. A failed switch restores the outgoing model. A managed per-profile llama-swap process still serves one model at a time, so use the shared or Host-managed layout for several Local models. Group Chat answers still run one member at a time.

## On the phone

A Team is one row in the sidebar and opens in its own window, also in the [phone view](../guides/Phone-Access.md).

## Who decides what

The Lead gives direction, and [Exec](Exec.md) does the scheduling. A Team is not a second scheduler and gives nobody new permissions. Each member keeps its own Agent's access level. The Steward only moves work that a recorded payload or delegation already authorizes, and you always keep the Owner gates.

**Status:** implemented in development builds, including planning, decisions, Team mail, the Burndown List, the three-column task board, in-place instruction updates, steering, returned-work visibility, Group Chat, failure recovery, Owner override and cancelled-work reopen, and GPU sharing. The Steward's deterministic job setup (with additive extension and dry-run validation), revocable delegation, change-driven briefs with decisions and unread mail, and read-only view are implemented. Final live multi-provider qualification and acceptance remain pending; the Burndown dependency graph and full Task Manager link are still to come.

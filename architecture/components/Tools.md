# Tools: real operations, under your control

[Architecture](../Overview.md) · [Components](Overview.md) · [Permissions and approvals](../Security.md)

A Tool lets a model ask for something to be done, instead of describing how it would be done. The application checks the request, does the work and returns the result.

```mermaid
flowchart LR
    A[Model asks] --> T[Tool Commodity]
    T --> H{Host: allowed?}
    H -->|yes| L[Library does the work]
    H -->|ask| O[You decide]
    O -->|allow| L
    O -->|refuse| R
    H -->|no| R[Clear refusal]
    L --> B[Bounded result]
    B --> A
    R --> A
```

## The Tools

| Area | Tools | Notes |
| --- | --- | --- |
| Files | `read`, `glob`, `grep`, `write`, `edit` | In the chat's folder; other folders depend on the access level |
| Commands | `run`, `run_output` and background commands | Two minutes by default and ten at most in the foreground; background commands up to two hours |
| Git | `git_inspect`, `git_history`, `git_diff` | Read-only |
| Web | `web_search`, `web_fetch` | Search runs through a contained, configurable engine |
| Files and data | `inspect`, `view_image`, `convert`, `read_sheet`, `find_rows` | Through [DataTypes](DataTypes.md) |
| Delivery | `send_file` | Puts a file in the chat for you to download, on the phone too |
| History | `recall_conversation` | Finds exact earlier messages and results |
| Skills | `skill_find`, `skill_open`, `skill_read` | See [Skills](Skills.md) |
| Teams | `team_read`, `team_message`, `team_report`, `team_manage`, `team_plan` | Only for a member of a [Team](../Teams.md) |
| Objectives | `objective_read`, `objective_update` | Only while an [Objective](../context/Objectives.md) is active in a Local chat |

Background commands carry on while the conversation continues. One conversation can have one, and the application can have four.

## Three access levels

| Level | What the Agent may do |
| --- | --- |
| **Read only** | Use Tools that read. Nothing changes files or sends anything |
| **Ask for Approval** | Work normally, and ask you before it changes files, runs commands or uses other folders |
| **Full access** | Use every Tool that the Agent has been given, including running commands as your Windows account |

The levels mean the same for Local, Claude Code, Codex and OpenCode sessions. Local Agents start with Full access and provider Agents start with Read only, unless you choose otherwise. Full access is not sandboxed: commands run with your own Windows permissions. [Permissions and approvals](../Security.md) has the details.

## Tesseract Tools and provider tools

Claude Code, Codex and OpenCode bring tools of their own. TesseractUI offers its Tools beside them and asks the model to prefer them, because they carry the same permissions, records and history whichever Model is working. Provider tools keep the provider's own permission settings.

| Model source | Tesseract Tools |
| --- | --- |
| Local | Yes; checked live |
| Claude Code | Yes; checked live |
| Codex | Yes; checked live |
| OpenCode | Yes; the live check is still to be completed |
| Antigravity | Not yet offered |

## When a model gets stuck

A model that repeats a refused call is a common failure. After the third identical refusal the application tells it so. After the fifth it ends the turn, so a loop cannot run through your hardware or your allowance.

Tool definitions take up context too. With Read only access the current set is ten Tools and about 3,900 tokens. With the other levels it is sixteen and about 6,300. An Agent only sees the Tools that apply to it.

## In the conversation

Consecutive calls are grouped under one collapsible heading with counts and status. Open a call to see what was asked, what came back and how long it took. Thinking that the provider exposes has its own group.

## Parallel reading pilot

An opt-in pilot lets a supported Local model run two independent reads or file searches at the same time. It is off by default.

## Next

Using outside MCP servers is planned. Computer Control, in which an Agent operates other applications, is a proposal.

**Status:** implemented and used daily. The shared Tool contract, results, refusals and approvals have been accepted. The final cross-provider qualification has passed on the Development build and awaits acceptance.

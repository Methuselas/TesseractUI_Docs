# Libraries: capabilities you build once

[Architecture](../Overview.md) · [Components](Overview.md)

A Library is versioned, reusable code for one coherent area. The Workspace Library reads and edits files. The Git Library reads repositories. A feature that needs one of those abilities opens the Library instead of writing it again.

Libraries are opened by name and version through one catalogue in [Exec](../Exec.md). A Library can offer functions to Agents as [Tools](Tools.md), offer functions only to other parts of the application, or both.

## Built-in Libraries

| Library | What it does | Offered to Agents |
| --- | --- | --- |
| Workspace | Reads, searches, writes and edits files, and runs commands, inside the folders a chat is allowed to use | Yes |
| Git | Inspects a repository, its history and its differences, read-only, without needing a Git installation | Yes |
| Web | Fetches a page's main content as bounded Markdown (with a short-lived page cache) or searches, within set destinations and size limits | Yes |
| DataTypes | Reads, views, converts, creates and edits documents, spreadsheets, presentations, PDFs and archives through the shared [DataTypes](DataTypes.md) service | Yes |
| Code | Asks [language servers you configure](Tools.md#code-intelligence) about the project's code | Yes |
| File Transfer | Hands one verified file from the workspace to you in the chat | Yes |
| Skill | Indexes, finds and opens [Skills](Skills.md) | Yes |
| Teams | Runs a member's [Team](../Teams.md): plan, board, Burndown, mail, and the Steward's deterministic jobs, briefs and delegation | In a Team |
| Objective | Holds an assignment, its tasks and its review gates | In a Local chat with an [Objective](../context/Objectives.md), and to Agents you [delegate](../context/Objectives.md#delegating-to-an-agent) to |
| Metaskill | Stores the foundation cards that several Skill packages share, once | No |
| Archive | Reads ZIP, TAR, GZIP, 7z and RAR; creates ZIP, TAR and 7z; extracts safely | Through DataTypes |
| Image | Generates an image and returns it as a verified attachment | Yes |
| Speech | Turns speech into text and text into speech | Through `transcribe_media` |
| MCP client | Talks to [outside MCP servers](Tools.md#outside-mcp-servers-and-legacy-plugins) | Their tools |
| VCM | Builds summaries and lookups from exact history | Through recall |
| Local Inference | The wire format, streaming and transport that local model servers have in common | No |

## Every function says what it means

Each Library function carries a complete definition: its inputs, its limits, what kind of action it is and what its results mean. The catalogue refuses a function whose definition is incomplete.

That has practical benefits:

- **Permissions are based on facts.** The Host knows that a function reads, writes or runs something because the Library declared it.
- **Outcomes are honest.** "No matches", "refused", "stopped half-way" and "failed" are different results, not variations on an error string.
- **Models see one definition.** The same text goes to a Local model and to Claude Code, Codex or OpenCode.

A Library reports what happened. It cannot grant itself access: the folder, conversation and identity come from the Host with each call and are never something a Model can type in.

## Built-in and packaged

Today's Libraries are compiled into the application. The goal is that each is published through the SDK as a single `.library` file, removed from the executable, and replaced by dragging in a new one and reloading. The [SDK](../../sdk/Overview.md) defines that format; a package is checked and listed today but cannot run.

**Status:** the catalogue and the Libraries above are implemented and in daily use in development builds. Loading a third-party Library is not available yet.

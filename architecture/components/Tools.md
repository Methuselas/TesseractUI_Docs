# Tools: real operations, under your control

[Architecture](../Overview.md) · [Components](Overview.md) · [Permissions and approvals](../Security.md)

A Tool lets a model ask for something to be done, instead of describing how it would be done. The application checks the request, does the work and returns the result. [Commands and Tools](../../guides/Commands-and-Tools.md) is the plain-language cheat sheet of every built-in Tool function and what you can type in a chat.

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
| Files | `read`, `glob`, `grep`, `write`, `edit`, `apply_patch` | In the chat's folder; other folders depend on the access level. A patch can change several files |
| Managing files | `delete`, `move`, `copy`, `make_dir` | One entry per call; nothing is replaced or removed recursively |
| Notebooks | `notebook_read`, `notebook_edit` | Jupyter cells; outputs and metadata are kept |
| Images | `generate_image` | Through the [route you choose](../../guides/Image-Generation.md) |
| Questions | `ask_user_question` | The Agent asks, you answer in the chat |
| Commands | `run`, `run_output`, background commands and `run_monitor` | Two minutes by default and ten at most in the foreground; background commands up to two hours. `run_monitor` waits up to a minute for new output |
| Code | `code_intelligence` | Definitions, references, implementations, hover text and diagnostics from [language servers you configure](#code-intelligence) |
| Git | `git_inspect`, `git_history`, `git_diff` | Read-only |
| Web | `web_search`, `web_fetch` | Search runs through a contained engine you enable (RustXNG/sources) or an optional hosted Brave/Exa API key; blocked and only-these-sites lists narrow results and fetch; `web_fetch` extracts main content with a short-lived cache |
| Reading files | `inspect`, `view_image`, `view_pdf`, `read_document`, `read_sheet`, `find_rows`, `list_archive` and others | Through [DataTypes](DataTypes.md) |
| Making and changing files | `convert`, `create_document`, `edit_document`, `create_sheet`, `edit_sheet`, `extract_archive`, `create_archive` and others | Through [DataTypes](DataTypes.md) |
| Delivery | `send_file` | Puts a file in the chat for you to download, on the phone too |
| History | `recall_conversation` | Finds exact earlier messages and results |
| Skills | `skill_find`, `skill_open`, `skill_read` | See [Skills](Skills.md) |
| Teams | `team_read`, `team_message`, `team_report`, `team_manage`, `team_plan` | Only for a member of a [Team](../Teams.md). The Lead keeps the plan, board, Burndown and decisions; can amend live work, steer a run, and start Steward jobs and delegations |
| Objectives | `objective_read`, `objective_update` | Only while an [Objective](../context/Objectives.md) is active in a Local chat |
| Delegated Objectives | `objective_manage`, `objective_review`, `objective_decide` | Only for an Agent you have [delegated](../context/Objectives.md#delegating-to-an-agent) to; not in Group Chat |

Background commands carry on while the conversation continues. One conversation can have one, and the application can have four. Waiting for output happens inside a single `run_monitor` call; nothing wakes the Agent later.

## Code intelligence

`code_intelligence` asks a language server about a file in the project folder. TesseractUI ships no language server and downloads none: you list the ones you have installed in `lsp_servers.json` in TesseractUI's data folder.

```json
{
  "servers": [
    { "id": "rust", "command": "rust-analyzer", "languages": { "rs": "rust" } }
  ]
}
```

The tool never edits a file, but a language server runs as your Windows account and may execute what a project tells its toolchain to. It therefore counts as a changing Tool: Read only does not offer it, and Ask for Approval asks first. Idle servers are stopped, and one that keeps failing is not restarted for a while.

## Web search and fetch

`web_search` runs through the contained Web engine: search source identities and locales come from that engine's own catalog, never from a hard-coded list. In **Settings → Web search** you choose which sources are enabled and may add one or both hosted providers, **Brave** (`braveapi`) and **Exa** (`exaapi`), by entering your API key. Keys are stored write-only in the Host's protected credential store and are never shown again; a missing or refused key reports `authentication_required` instead of pretending results exist. A failed search has its own honest summary and never reads as snippets.

`web_fetch` returns the page's main readable content as untrusted Markdown: it selects the main/article/content region, drops navigation and other page furniture, and keeps headings, lists, code blocks, tables and links. It keeps a short-lived copy of recent pages in memory (at most 5 minutes, 16 pages and 8 MiB); the page's `Cache-Control` can shorten that or forbid storing it, and `no-store` is never kept. Continuing a long page reads one held copy instead of downloading it again. Every reuse rechecks the caller's destinations, blocked/only-these-sites lists and revocation. Results report `redirected` when redirects were followed, `redirect_host` (host only; never contacted) when a redirect was refused, and `cached_age_seconds` when a new read comes from a held copy.

- **Blocked sites** and **Only these sites** narrow search results and `web_fetch`; they never grant a destination and do not change which engines are contacted.
- No engine is enabled by default, and TesseractUI chooses no silent default endpoint. On a fresh data root `web_search` reports that no engine is selected until you configure the Web tools/search backend. A SearXNG-compatible configured endpoint is also supported through the Web configuration.
- `web_search`/`web_fetch` stay declared changing/Write Tools; no JavaScript rendering or browser is used; there is no new egress permission. `web_fetch` keeps the 16 KiB default / 64 KiB maximum result bounds.

## Three access levels

| Level | What the Agent may do |
| --- | --- |
| **Read only** | Only Tools that read. No file changes, commands, web search or web fetch |
| **Ask for Approval** | Every Tool the Agent has been granted; asks you before a file change, a command, a web search/fetch or another folder |
| **Full access** | Every Tool the Agent has been granted without asking, including commands run as your Windows account (not sandboxed) |

The levels mean the same for Local, Claude Code, Codex and OpenCode sessions. Local Agents start with Full access and provider Agents start with Read only, unless you choose otherwise. **Tool access limits Tesseract's own Tools only**; the provider's own permission setting separately governs the provider's tools. [Permissions and approvals](../Security.md) has the details.

## Tesseract Tools and provider tools

Claude Code, Codex and OpenCode bring tools of their own. Each **Model** has a **Use Tesseract Tools** box (in the Model editor); it is off by default for existing Models, so an existing frontier Model uses its own tools until you tick it. Local Models have no native tools and always use Tesseract's; Antigravity has no box and is unchanged.

- **Box on:** Tesseract's Tools are used wherever Tesseract has the matching Tool, and the provider's duplicate Tools are switched off. What only the provider has stays: Claude Code keeps its sub-agent Tool, Codex keeps its own MCP servers while shell/web search are off and its sandbox is read-only with approval never (`apply_patch` and `view_image` cannot be removed), OpenCode's own read/search/edit/shell/web/question/skill tools are denied while `subagent` and its MCP servers stay. Tesseract's Tool access still limits what Tesseract's Tools may do.
- **Box off:** the provider's own Tools are used for file, shell, web and Git work, and Tesseract withholds its overlapping Tools (`NATIVE_TOOLS_DO`) from that turn. Group Chat and closed turns keep Tesseract's Tools when the provider cannot use its own. Ticking the box is recommended when you want one permission control, Tesseract's records/history and cross-Engine consistency; unticked Claude Code Models gain Claude Code's own file, shell and web Tools (its prompts-off permission mode decides what runs).
- The provider's own Tools keep the provider's own permission settings; Tesseract does not claim native and Host approvals are unified. Tool access only limits Tesseract's Tools and never grants a Tool the Agent lacks.

| Model source | Tesseract Tools |
| --- | --- |
| Local | Always Tesseract's; checked live; no box |
| Claude Code | Yes; checked live for Tesseract tool delivery; the Use Tesseract Tools box's unticked/ticked account states are not yet live-qualified |
| Codex | Yes; checked live for Tesseract tool delivery; the box's unticked/ticked account states are not yet live-qualified |
| OpenCode | Yes; Tesseract tool delivery accepted after live checks (lists 21 Tools, calls, refusals, Stop at approval, Stop running command, timeout, five identical refusals). With the box ticked live runs used Tesseract Tools 3/3; box unticked used OpenCode's own read/glob in the run completed (other unticked runs hit the free usage limit). OpenCode's Code Mode validates arguments before Tesseract sees them |
| Antigravity | Always offered through its per-turn loopback MCP server; native side-effect Tools denied; checked live with known limits: the Antigravity model reports no declaration for `run`, `pdf_edit`, `plan_update` or `transform_image`, and agy abandons an MCP call after 3 minutes |
| Anthropic API | No Tesseract Tools in the current native adapter (deferred) |

## When a model gets stuck

A model that repeats a refused call is a common failure. After the third identical refusal the application tells it so. After the fifth it ends the turn, so a loop cannot run through your hardware or your allowance.

Tool definitions take up context too, so an Agent only sees the Tools that apply to it, and Read only access offers a smaller set.

## In the conversation

Consecutive Tool calls are grouped under one collapsible heading with counts and status; the function name appears once under that grouping, not repeated in the heading. Open a call to see what was asked, what came back and how long it took. Thinking that the provider exposes has its own group and shows a single overall state (in progress, completed or failed), never both completed and in progress at once.

## Parallel reading pilot

An opt-in pilot lets a supported Local model run two independent reads or file searches at the same time. It is off by default.

## Outside MCP servers and legacy plugins

You can connect outside MCP servers and import compatible legacy plugins from **Settings → MCP** and **Settings → Plugins**. Their tools use the same single Tool route, permissions, approvals, results and history as the built-in Tools.

- **MCP servers.** Add a local command or a remote URL. Servers start disabled; **Test / Connect** is the explicit action that launches a local server or contacts a remote one, and opening Settings never starts or contacts anything. After connecting, choose which tools the server reported to expose. Each Agent then needs an explicit grant for each exposed tool.
- **MCP safety.** External tools are treated as changing/Write by default, because a server's own annotations are not trusted. Read only hides them, Ask for Approval asks you through the usual approval dialog, and Full access allows only the tools that Agent was granted. Remote servers require HTTPS (loopback HTTP is allowed) with no hidden proxy, redirect or ambient credentials. OAuth is not supported yet. Credentials are stored write-only in the Host's protected credential store for your Windows account; server files and the Settings page hold only names.
- **Legacy stores.** TesseractUI reads Codex, Claude Code and OpenCode stores without modifying them. Import copies what it supports into TesseractUI storage and leaves the provider's store untouched. Codex and Claude declarative plugins bring MCP server declarations and Skills; other pieces are reported honestly as unsupported.
- **OpenCode JS/TS plugins.** Import, refresh and Retry load run the plugin only inside the contained compatibility worker, never when you open Settings or read the page. The worker has an embedded JavaScript engine with no filesystem, network, process, environment or secret access and exposes only a closed `@opencode-ai/plugin` tool shim. Unsupported APIs fail closed with a listed reason. Declared custom tools appear on the Plugins page; each tool must be explicitly exposed, the plugin enabled and each Agent granted the tool before a model can call it. They use the same changing/Write default, Read only, approval, timeout, cancellation and result bounds as other external tools.
- **Current limits.** Each OpenCode tool call runs in a fresh contained worker, so plugin state does not carry between calls. Import supports a single entry module importing only `@opencode-ai/plugin`; local/relative module imports and host-call APIs fail closed. This is compatibility for legacy OpenCode plugins only, not a general scripting runtime.

## Tools as components

Built-in Tools are compiled into the application today. The goal is that they are published through the [SDK](../../sdk/Overview.md) and removed from the executable. A `.tool` package can already be switched on through the application's API, and models can then call it. It gives a built-in function a second name and can only narrow what it accepts, so permissions and approvals are those of the built-in function. There is no screen for this yet.

## Next

Computer Control, in which an Agent operates other applications, is a proposal.

**Status:** built-in Tools are implemented and used daily. The shared Tool contract, results, refusals and approvals have been accepted; OpenCode live checks (lists, calls, refusals, Stop at approval, Stop/timeout, five identical refusals) were accepted and BUG-0367 (OpenCode importing a legacy user `auth.json` into the per-Model database) is fixed by per-Model OpenCode data/state folders and credential-row cleanup. Web fetch main-content extraction, short-lived page caching and redirect-host reporting are implemented in the current release candidate. The per-Model Use Tesseract Tools box, hosted Brave/Exa search keys and only-these-sites filtering are implemented in the current release candidate; hosted live search with a real key and packaged Settings checks remain to be qualified. Antigravity live checks passed with the limitations listed above. Outside MCP servers and legacy plugin tools are implemented in development builds; Release application qualification and final acceptance are pending.

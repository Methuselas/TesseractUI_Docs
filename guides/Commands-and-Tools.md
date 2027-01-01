# Commands and Tools

[Home](../README.md) · [Tools](../architecture/components/Tools.md) · [Teams](../architecture/Teams.md)

This page is the plain-language cheat sheet: what you can type in a chat, and what Tesseract's Tools are actually called.

There are two different things:

- **Prompt commands** are short text commands *you* type in the chat box.
- **Tools** are functions the *model* calls when you ask for work. Most of the time you do not type a Tool name at all; you ask in ordinary language and the model calls the right Tool if its Agent has been granted it and its access level allows it.

## Prompt commands

There is currently **one** built-in prompt command:

| You type | What it does |
| --- | --- |
| `/compact` | Runs manual compaction in a Local conversation using Classic compaction. It needs no pending attachments, Make Objective must be off, and VCM mode refuses it. You can also see [compaction](Inference.md) happen automatically at the Agent's threshold. |

Nothing else is a slash command. Text like `/team` or `/image` is sent to the model as ordinary chat text; ask for the work instead ("create a Team task…", "draw an image of…"). The model only receives the Tools allowed by its Agent's grants, the chat's project folder and the chat's access level.

## Asking in plain language

You can simply describe the result:

- "Read `README.md` and explain the setup."
- "Find every use of `oldName` and rename it."
- "Run the tests and tell me what failed."
- "Open `budget.xlsx`, read the Summary sheet and find every row for March."
- "Make a Word document from these notes."
- "Turn this PDF page into an image."
- "Create a Team task for reviewing the parser, then tell me what is ready."
- "What did we decide earlier about the cache?" — the model can search the exact chat history.
- "How much context is left in this chat?" — where the Engine reports it.

You can name a Tool explicitly when you want to be specific ("use `read` on…", "use `web_search` for…"), but you do not need to know the JSON arguments. The model fills those in from the Tool's description.

## How Tool access works

Every model source can call Tesseract's own Tools, but only what is allowed:

- **Read only** offers Tools that change nothing. Changing files, commands, web search/fetch, image generation and other Write Tools are withheld.
- **Ask for Approval** offers the Agent's Tools and asks you before a change, a command, web access or a use of another folder.
- **Full access** offers the Agent's granted Tools without asking. Commands run as your Windows account without a sandbox.

**Tool access limits Tesseract's own Tools only.** Each Model also has a **Use Tesseract Tools** box in the Model editor (off by default for existing Claude Code, Codex and OpenCode Models; Local has no box and always uses Tesseract's; Antigravity has no box):

- **On:** Tesseract's Tools replace the provider's duplicate Tools (file, shell, web, Git); provider-only Tools stay. Tesseract Tool access still limits what Tesseract's Tools may do.
- **Off:** the Model uses its provider's own Tools; Tesseract withholds its overlapping Tools for that turn (Group Chat and closed turns keep Tesseract's Tools). Unticked Claude Code Models get Claude Code's own file, shell and web Tools.

Provider-native permissions stay separate from Tesseract Tool access; native and Host approvals are not unified.

**Web search and fetch** are configured in **Settings → Web search**: enable the contained engine sources you want (RustXNG catalog identities are discovered, not hard-coded), optionally add a Brave or Exa API key (stored write-only/protected), and set **Blocked sites** or **Only these sites** (applied to results and fetch, never a grant). No engine is enabled by default; failures report honest statuses such as `no_engines_enabled` or `authentication_required`. `web_fetch` extracts the page's main readable content as untrusted Markdown, keeps a short-lived copy (at most 5 minutes; `Cache-Control` can shorten it or forbid storing it), reports redirect outcomes (a refused redirect names only its host), and rechecks destination rules on every reuse.

Tools also depend on the chat situation: a Team Tool is only offered to a Team member, Objective Tools only while an Objective or delegated assignment applies, and command Tools need command access and a project folder. External MCP servers and plugins add their own tools under their own grants; those names come from the server or plugin, not from this list.

## Built-in Tools

There are **76 built-in Tool functions** in source (counting conditional Tools such as the six Windows background-command Tools and the Objective/Team variants). They are grouped below by the Library that provides them.

### Files and commands - Workspace Library (20)

Always available in folder chats, subject to the access level. `run` and `run_output` also need command access and an assigned project folder.

| Tool | What it does |
| --- | --- |
| `read` | Read a file by lines or list a folder, with sha256 and continuation. |
| `glob` | Find paths matching a glob pattern. |
| `grep` | Search file contents with a regex or literal text. |
| `write` | Create a file, or replace one when the sha256 matches what you read. |
| `edit` | Apply exact text replacements to one file, all or nothing. |
| `apply_patch` | Add, update, delete or move several files in one checked call. |
| `delete` | Delete one file (with its sha256) or one empty folder. |
| `move` | Rename or move one file or folder; never replaces. |
| `copy` | Copy one file; never replaces. |
| `make_dir` | Create a folder and missing parents. |
| `notebook_read` | Read the cells of a Jupyter notebook without showing outputs. |
| `notebook_edit` | Insert, replace or delete notebook cells without executing them. |
| `run` | Run one foreground shell command (PowerShell on Windows) in the project folder. |
| `run_output` | Read retained stdout/stderr of an earlier `run` without running anything again. |

On Windows Local turns with managed background processes, six more Tools are offered:

| Tool | What it does |
| --- | --- |
| `run_start` | Start a managed background command and return a job id. |
| `run_status` | Read a background job's state and exit facts. |
| `run_read` | Read a job's retained stdout/stderr bytes. |
| `run_monitor` | Wait up to 60 seconds for new background output; nothing wakes the Agent afterwards. |
| `run_stop` | Request cancellation of a managed job. |
| `run_list` | List active and recent managed jobs in this conversation. |

### DataTypes - files and media (27)

Automatic in chats, subject to the access level. Read Tools can inspect files, attachments and temporary handles; Write Tools create or change files or return a temporary handle.

| Tool | What it does |
| --- | --- |
| `inspect` | Identify a file, attachment or handle and return its metadata. |
| `read_document` | Read document text or structured blocks (PDF, Word, OpenDocument, RTF, PowerPoint). |
| `ocr` | Recognize text in a raster image or one PDF page with the embedded offline OCR engine. |
| `inspect_media` | Read audio or video metadata such as format, duration, size and tracks. |
| `extract_frame` | Extract one video frame at a chosen time as a PNG image to view. |
| `view_pdf` | Review PDF pages or a region as an image. |
| `read_sheet` | Read spreadsheet sheets, ranges and typed cells. |
| `find_rows` | Find rows whose cell in one column matches a value. |
| `view_image` | Show an image, attachment or staged image to the model. |
| `read_sqlite` | Read SQLite tables and typed rows without changing the source. |
| `read_structured` | Read one bounded JSON value by JSON Pointer from JSON, JSON Lines, notebooks, YAML, TOML or CSV. |
| `list_archive` | List and verify archive members without writing them. |
| `pdf` | Read-only PDF information and checks through the provisioned PdfCraft tool. |
| `transcribe_media` | Transcribe audio or a video's audio track through the speech service. |
| `create_document` | Create a minimal DOCX, ODT, PPTX or ODP document/presentation. |
| `edit_document` | Quote-anchored edits to DOCX, ODT, PPTX and ODP files, including adding slides. |
| `create_sheet` | Create an XLSX or ODS workbook. |
| `edit_sheet` | Edit XLSX or ODS cells, formulas, sheets and basic formats. |
| `create_image` | Create a raster image (PNG, JPEG, GIF, BMP, TIFF, WebP). |
| `transform_image` | Transform or convert a raster image between those formats. |
| `create_archive` | Create a ZIP, TAR, GZIP or 7z archive. |
| `extract_archive` | Extract selected archive members to a workspace folder. |
| `edit_sqlite` | Make transactional edits to a copy of a SQLite database. |
| `convert` | Convert between supported formats, including rendering Office files to PDF. |
| `pdf_edit` | Render or edit PDFs through the provisioned PdfCraft tool. |
| `transform_media` | Convert or trim audio and video through the supervised ffmpeg worker. |
| `synthesize_speech` | Convert bounded text to speech and produce a WAV file. |

### Git and code (4)

| Tool | What it does |
| --- | --- |
| `git_inspect` | Read repository status, branches and metadata. |
| `git_history` | Read commits and history. |
| `git_diff` | Read working-tree or commit differences. |
| `code_intelligence` | Ask configured language servers for definitions, references, implementations, hover and diagnostics. Needs command access and a server in `lsp_servers.json`. |

### Web, images and delivery (4)

| Tool | What it does |
| --- | --- |
| `web_search` | Search through engines enabled in Settings → Web search (contained RustXNG sources, optional Brave/Exa API keys); blocked/only-these-sites lists apply. |
| `web_fetch` | Fetch and extract a web page's main readable content as bounded untrusted Markdown; short-lived page cache with destination rechecks; refused redirect names the host; blocked/only-these-sites lists apply; no JavaScript rendering. |
| `generate_image` | Ask your chosen image route (built-in engine, API or ComfyUI) for an image. |
| `send_file` | Put a verified workspace file in the chat for you to download. |

### Asking and Skills (4)

| Tool | What it does |
| --- | --- |
| `ask_user_question` | Ask you one question in the same turn, with optional choices. Not in Group Chat. |
| `skill_find` | Search enabled Skills for cards relevant to a concern. |
| `skill_open` | Read selected Skill cards or a Skill's `SKILL.md`. |
| `skill_read` | Read a text file inside one Skill's folder. |

The three Skill Tools are offered only when the Agent's **Use Skills** switch is on and at least one Skill is enabled.

### Teams (5)

Offered only to a member's own Team conversation. A Group Chat turn can read that Team only.

| Tool | What it does |
| --- | --- |
| `team_read` | Read overview, work, mine, item, gates, messages, plan or room. |
| `team_message` | Send Team mail or acknowledge your own mail. |
| `team_report` | Submit your item result, open a gate or update a gate. |
| `team_plan` | Open/revise the plan, raise/propose/resolve/rule out/confirm/wait for/require-owner on decisions, and link work. |
| `team_manage` | Lead actions: add/update items, set dependencies, assign, release, stop, steer, cancel, recover, accept, return, defer, open discussions, decide Group Chat tool calls, and start/continue Steward jobs and delegations. |

`team_manage`'s Steward actions are `steward_job`, `steward_delegate` and `steward_revoke`; there is no separate `steward` Tool function. See [Teams](../architecture/Teams.md) for the full Steward behaviour.

### Objectives, planning and work record (12)

These appear only when the matching context exists:

| Tool | Offered when | What it does |
| --- | --- | --- |
| `objective_read` | An active Local Objective | Read the Objective execution state and selected task. |
| `objective_update` | An active Local Objective | Record task progress, add tasks, block/fail, complete or stop. |
| `plan_read` | Any ordinary conversation | Read the chat's Plan, Tasks and Burndown list; in a Team member chat it also reads the Team plan and board. |
| `plan_update` | Any ordinary conversation | Maintain the chat's Plan and Tasks with a revision. |
| `objective_manage` | You delegated Objective management to this Agent | List, inspect, create, assign, act on or retry delegated Objectives. |
| `objective_review` | You delegated Objective review to this Agent | Read revision-pinned review windows and evidence. |
| `objective_decide` | You delegated Objective review to this Agent | Record verification or acceptance decisions the delegation allows. |
| `work_read` | DLPFC work record is On, outside Group Chat | Read the current job, purpose, Objective position and saved activity. |
| `work_update` | DLPFC work record is On, outside Group Chat | Set the current purpose and next step. |
| `work_job` | DLPFC work record is On, outside Group Chat | Start a new job or resume a set-aside job. |
| `work_note` | DLPFC work record is On, outside Group Chat | Record a decision or a ruled-out approach for the current job with exact evidence references. |
| `work_constraint` | DLPFC work record is On, outside Group Chat | Record a simple rule from your own message for the job or chat; calls that would break it are held for your decision. |

### Conversation history and context (3)

Offered to live turns when the conversation's history can be opened:

| Tool | What it does |
| --- | --- |
| `recall_conversation` | Search earlier exact messages and inline Tool results, or read a quoted reference. Read-only. |
| `chat_declarations` | Read the Objective, constraints and corrections in force in this conversation, in exact words. |
| `context_status` | Read how much of this turn's context is left, where the Engine or Local estimate reports it. It cannot compact or raise a limit. |

## Counting

| Category | Tool functions |
| --- | ---: |
| Workspace files and commands | 20 |
| DataTypes | 24 |
| Git and code | 4 |
| Web, images and delivery | 4 |
| Asking and Skills | 4 |
| Teams | 5 |
| Objectives, planning and work record | 12 |
| Conversation history and context | 3 |
| **Total built-in Tool functions** | **76** |

Two notes about the count:

- The six Windows managed background-command Tools, the DLPFC work Tools, the delegated Objective Tools and the Team Tools are conditional; a particular turn sees only the subset it is allowed and needs.
- `.tool` packages can expose an alias of a built-in function under a new name, and outside MCP servers and plugins can add their own tools. Those are extra names at runtime, not additional built-in functions.

**Last checked against the source: 1 January 2027.**

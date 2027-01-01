# Roadmap

[Home](README.md) · [Architecture](architecture/Overview.md) · [FAQ](FAQ.md)

**Stage: pre-alpha. Last updated 1 January 2027.**

This page shows what works, what is being built and what comes later. It contains no dates and is not a promise. "Working" means working in development builds, which are not public yet.

## At a glance

| Area | State |
| --- | --- |
| Claude, Codex, OpenCode and Local models | Essentially fully working |
| Model swapping within a chat | Working |
| Internal Llama Server, Get models, resource limits | Working |
| VCM and the Context HUD | Working. Tuning continues |
| Tools, approvals and refusals | Working |
| Outside MCP servers, legacy plugins and OpenCode compatibility | Working in development builds; Release qualification and acceptance pending |
| Archetypes | Working, eleven roles |
| Skills, and Skills in force | Working |
| Documents, spreadsheets, presentations, PDFs and archives | Working in development builds |
| Code intelligence | Working with language servers you configure |
| Objectives | Working. Delegating them to an Agent is done through the API; no screen yet |
| Trash | Working |
| Teams | Working, final acceptance pending |
| Phone access | Working in the browser. Wider testing in progress |
| Antigravity | Working with Tesseract Tools. Final qualification pending |
| Strata and Flyx servers | Install, update and setup built; live qualification pending |
| Guided server setup | Built; being tested |
| Image generation | API and own-server routes working. Built-in engine and ComfyUI control built; being tested |
| DLPFC work record | Working. Silent by default |
| SDK | In development. Device and Tool packages work; not published |
| Interface | Redesign in progress |
| Memory, Avatars, Computer Control | In design |

## Recently finished

- **Working with documents.** Agents read document text, view PDF and Office pages, create and edit Word documents, spreadsheets with formulas and presentations, convert text encodings, and list and extract archives. [DataTypes](architecture/components/DataTypes.md)
- **Code intelligence.** Definitions, references and diagnostics from your own language servers. [Tools](architecture/components/Tools.md)
- **Delegated Objectives.** You can let a chosen Agent manage or review Objectives. [Objectives](architecture/context/Objectives.md)
- **Waiting for a command.** An Agent can wait for new output from a background command. [Tools](architecture/components/Tools.md)
- **DLPFC.** A work record for every conversation that warns about and then blocks a repeating step. [DLPFC](architecture/context/DLPFC.md)
- **More file Tools.** Delete, move, copy, new folders, patches across several files and notebook editing. [Tools](architecture/components/Tools.md)
- **Agents can ask you.** A question with options, answered in the chat. [Tools](architecture/components/Tools.md)
- **Readable web pages.** `web_fetch` extracts main content as Markdown, keeps a short-lived page cache and names a refused redirect host. [Tools](architecture/components/Tools.md)
- **Owner control in Teams.** You can override failed, exhausted or cancelled Team work, including reopening cancelled work that never ran; the record keeps the reason and actor. [Teams](architecture/Teams.md)
- **History recall for every model source.** Claude, Codex and the others can search TesseractUI's exact history too. [VCM](architecture/context/Virtual-Context-Management.md)
- **Thinking, shown.** Where a model exposes its thinking, the chat shows it and how long it took.
- **Team Steward.** Software that keeps the Lead's bookkeeping, with no extra model. [Teams](architecture/Teams.md)
- **Changing models in a chat.** A new model, also from another provider, picks up where the last one left off. [How it works](architecture/inference/Model-Runtime.md)
- **Local models without the setup.** TesseractUI installs, checks and runs llama.cpp, finds models on Hugging Face and suggests a version for your graphics card. [Internal Llama Server](architecture/inference/Internal-Llama-Server.md)
- **Resource limits.** You decide how much memory TesseractUI may use. The processed state of a conversation can also be parked on disk. This is not always faster.
- **One contract for every Tool.** Results, refusals and approvals mean the same thing with every model that can use Tesseract Tools. Approvals were also checked on a physical Android phone. [Tools](architecture/components/Tools.md)
- **Outside MCP servers and legacy plugins.** Add or import MCP servers with explicit connect, tool exposure and per-Agent grants; import Codex and Claude plugin MCP/Skills; run compatible OpenCode JS/TS custom tools in a contained worker with no Host file, network, process or secret access. [Tools](architecture/components/Tools.md) and [Permissions and approvals](architecture/Security.md)
- **Archetypes.** Eleven roles for Agents, chats and Team members. [Archetypes](architecture/AAA/Archetypes.md)
- **Teams.** A Lead, a task board, a plan with decisions, a Burndown List, Group Chat and an activity record. [Teams](architecture/Teams.md)
- **Spreadsheets.** Agents read real rows, sheets and formulas. [DataTypes](architecture/components/DataTypes.md)
- **Trash.** Restore, delete permanently or empty. Chats are removed after 30 days.

## Being worked on

- **Antigravity:** final qualification with Tesseract Tools.
- **Images and server setup:** trying the built-in engine, ComfyUI control and guided setup from start to finish.
- **Strata and Flyx:** packaged support is built; live server and model qualification is still pending.
- **Teams:** final acceptance. Group Chat works, but is slow with Local models because members answer one at a time, and it has not been fully tested yet.
- **Phone access:** wider testing of files, approvals and reconnecting.
- **The interface:** the screenshots you see are not the final design.
- **The SDK and packaged Devices:** see below.

## Next

- **Testing on the hardware we design for:** an RTX 2080 with 32 GB of DRAM, and choosing models for a graphics card with 8 GB.
- **MCP servers and legacy plugins:** Release application qualification and final acceptance.
- **More file formats** through DataTypes.

## Everything becomes a component

This is the long-term shape of TesseractUI. Devices, Libraries, Tools, DataTypes, Commodities and plain Agent Skills are the six kinds of component. The goal is that every one of TesseractUI's own parts of these kinds is published through the SDK (as a single file, or for Skills the usual `SKILL.md` folder) and removed from the main executable, leaving the trusted core. To replace one, you drag in the new file and reload the app. WebAssembly makes this possible, because a component is portable, sandboxed and can only use what the Host gives it.

| Step | State |
| --- | --- |
| Shared SDK contracts | Done |
| The application uses those contracts | Done |
| Loading packaged code safely | Done |
| Devices as packages | Working; release-build check pending |
| Tools as packages | Working through the API; no screen yet |
| Libraries, DataTypes and Commodities as packages | Planned |
| Publishing every built-in component through the SDK and removing it from the executable | Planned |
| Publishing the SDK | Planned |

[About the SDK](sdk/Overview.md) · [Component packages](sdk/Component-Packages.md)

## In design

These exist as documents, not as features.

- **[Memory](architecture/context/Memory.md):** lasting knowledge that belongs to a Skill, an Archetype or an Avatar.
- **[Avatars](architecture/AAA/Avatars.md):** a personal identity that stays the same when the model changes.
- **Computer Control:** letting an Agent use other applications, with your permission.
- **Faster Local models:** experiments with llama.cpp for running larger models on smaller graphics cards. This is research and is not part of the app.

## Before the first public Alpha

The Alpha will be a product that people can use without a developer standing by.

| Area | What has to be true |
| --- | --- |
| Models | Setting up, tuning and swapping works without help |
| Context | Long conversations stay reliable, and old work can be found |
| Tools and approvals | Predictable with every supported provider |
| Skills and DataTypes | Found, used and explained correctly |
| Hardware | Tested on the systems we design for |
| Interface | The redesign is finished and ordinary tasks are easy |

## How this page changes

It is updated when priorities or readiness change, not with every commit. A public changelog will start with the first public release.

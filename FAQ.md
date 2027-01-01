# Frequently asked questions

[Home](README.md) · [Roadmap](ROADMAP.md)

## Can I download TesseractUI?

Not yet. It is in pre-alpha. A download and setup guide will follow when people can use it without help.

## Is this another chat window for AI?

Chat is one way to use it. Behind the chat, TesseractUI keeps the work: files, history, permissions, Teams and models are separate parts of the application. See the [architecture](architecture/Overview.md).

## Is it free?

It is intended to stay free and open source, without a subscription or paid features. You may have to pay a provider for its models. Donations are optional. The licence will be published by the project owner.

## Can I change models in the middle of a chat?

**Yes.** If your Claude session runs out of tokens, swap to Codex, a Local model or another one, and it picks up where the last model left off. TesseractUI keeps the conversation, so the new model can work from it.

The private session inside a provider does not move, and models differ in ability and context size. A smaller model may need the older part of a long chat in summarised form. [How swapping works](architecture/inference/Model-Runtime.md)

## Which models can I use?

Claude, Codex, OpenCode and Local models are essentially fully working. OpenCode can be limited to free models. Antigravity works with Tesseract Tools; final qualification is pending. Strata and Flyx can be installed and set up from the application; live server/model qualification is pending. [Current state](architecture/inference/Model-Runtime.md)

## Do I have to install a llama server?

No. TesseractUI can install and run llama.cpp for you. If you already run your own llama-swap or llama-server, you can use that instead. [Internal Llama Server](architecture/inference/Internal-Llama-Server.md)

## Do I need an expensive graphics card?

No. TesseractUI is designed for lower-end systems, with an **RTX 2080 and 32 GB of DRAM** as the target. Testing on such a system is still to come. Remote models need no graphics card at all. [Hardware](guides/Inference.md)

## Does VCM give a model infinite memory?

No. A model still has a limited window. VCM manages what goes into it and keeps the exact history available. A model can still overlook something. [Virtual Context Management](architecture/context/Virtual-Context-Management.md)

## What is the difference between an Agent, an Archetype and an Avatar?

The Agent does the work and holds the permissions. The Archetype is its role, for example Code Reviewer. The Avatar will be a lasting personal identity. Agents and Archetypes work now. Avatars are in design. [AAA](architecture/AAA/Overview.md)

## What are Tools, Skills and DataTypes?

A Tool is something an Agent can do. A Skill is know-how. A DataType understands a file format. [Components](architecture/components/Overview.md)

## Is there a list of commands and Tools?

Yes. `/compact` is the one prompt command you type; most other work is done by asking in plain language and letting the model call its Tools. [Commands and Tools](guides/Commands-and-Tools.md) lists the command and all 76 built-in Tool functions by group.

## Can I build my own components?

Not yet. The [SDK](sdk/Overview.md) is in development. It is meant to cover Tools, Libraries, DataTypes, Devices, Commodities and plain Agent Skills; SkillForge skillsets are built with PASS instead. Today you can already add a Skill folder.

## Can I connect outside MCP servers or legacy plugins?

Yes, in development builds. Settings → MCP connects local or remote MCP servers and lets you expose chosen tools; Settings → Plugins imports Codex and Claude MCP/Skills and compatible OpenCode JS/TS plugins through a contained compatibility worker. Nothing starts or runs when you open the pages; servers and tools stay disabled until you enable, connect/expose and grant them to an Agent. External tools are treated as changing by default, so Read only withholds them and Ask for Approval asks you. Provider stores are only scanned and are never modified. [Tools](architecture/components/Tools.md) and [Permissions and approvals](architecture/Security.md) have the details.

## Can Agents work together?

Yes, in development builds. A [Team](architecture/Teams.md) has a Lead, a task board, a plan and a Group Chat. Members can use different models. With Local models on one graphics card they take turns, which is slower.

## Can I use it from my phone?

Yes, in development builds. Your phone's browser connects to your own computer over Tailscale. You can continue chats, answer approvals and exchange files. There is no separate phone app. [Phone access](guides/Phone-Access.md)

## Does an Agent do things without asking me?

That is your choice. Tool access (Read only, Ask for Approval or Full access) can be set per Model, Agent or chat and limits Tesseract's own Tools. Each frontier Model also has a per-Model **Use Tesseract Tools** box (off by default) that chooses between Tesseract's Tools and the provider's own. With Full access, commands run under your own Windows account, without a sandbox. [Security](architecture/Security.md)

## Does local-first mean that nothing leaves my computer?

No. A remote model has to receive the text it works on, and some Tools use the internet. With a Local model, the thinking happens on your own computer.

## Can I delete a conversation for good?

Yes. Deleted chats go to Trash, where you can restore them, delete them permanently or empty everything. After 30 days they are removed. Local recovery backups are separate and may still contain older data.

## What is the DLPFC?

A work record that keeps track of what an Agent is doing and what is left, and stops it from repeating the same step. It works in development builds and is silent unless you turn it on. [How it works](architecture/context/DLPFC.md)

## Can TesseractUI make images?

Yes, three ways: a built-in engine on your own graphics card, an image API, or your own ComfyUI. The first and last are new and still being tested. [Image generation](guides/Image-Generation.md)

## Can I help?

Interest, feedback and sharing the project are welcome. Rules for contributing will be published with the SDK. If you would like to support development, you can [buy me a coffee](https://buymeacoffee.com/Methuselas).

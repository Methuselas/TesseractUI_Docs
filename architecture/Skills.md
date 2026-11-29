# Skills: competence independent of the model

[Architecture](Overview.md) · [Archetypes](AAA/Archetypes.md)

Skills represent reusable knowledge and methods. They are distinct from the Agent's work identity, the Avatar's personal identity and the Archetype's job description.

> Installed does not mean resident in model context.

TesseractUI uses a system-wide Skill Library. An enabled Agent can discover eligible installed Skills without copying every package into its configuration or filling its context with instructions it does not currently need.

Two package kinds are accommodated by one Skill system: ordinary Agent Skills-compatible folders containing `SKILL.md`, and richer SkillForge releases. SkillForge can distribute finished competence packages; Tesseract consumes them without requiring the PASS authoring system as a runtime dependency.

## Discovery and use

The first implemented slice builds indexes outside the model. Relevant packages or cards can be discovered through lexical matching, with eligible hints and selected material admitted through Context Runtime. SkillForge releases are not automatically injected wholesale into context. Explicit requests and package-specific restrictions remain meaningful.

Consider an Agent helping with software development. A language-specific Skill can offer testing techniques or conventions when the task calls for them. The model provides reasoning, the Skill provides relevant procedure, and any execution remains subject to Tool and Host authority.

The design separates reusable competence from the Engine that happens to use it. Future competence-history or Skillset Memory features require their own approved design and provenance rules; they are not implied by package discovery.

**Status:** first Skill Commodity slice implemented, with broader functional qualification and integration required for Alpha. Richer learning and Memory interoperability remain future work.

## Current development build

Actual pre-alpha interface screenshots. Select an image for the original resolution. These illustrate the interface, not complete feature qualification.

**Skill Library** — Installed SkillForge packages, searchable entries and Skill hints.

[![Skills settings showing four installed SkillForge packages and discovery controls](../assets/TesseractUI_Skills_Page.png)](../assets/TesseractUI_Skills_Page.png)


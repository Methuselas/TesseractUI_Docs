# Skills: competence independent of the model

[Architecture](../Overview.md) · [Components](Overview.md) · [Archetypes](../AAA/Archetypes.md)

A Skill is reusable know-how: how to review a change, test a Rust crate or structure a report. It belongs to neither the model nor the Agent, so a Skill you install today can help a different model tomorrow.

> Installed does not mean resident in the model's context.

## Two kinds, one system

| Kind | What it is |
| --- | --- |
| Agent Skills folder | A folder with a `SKILL.md`, the widely used open format |
| SkillForge release | A finished competence package of small, individually addressable cards |

SkillForge manufactures and distributes packages, and TesseractUI uses them. You need no authoring tools to install one. Both kinds live in one place, the `SKILLS:` folder, and are searched together.

When several packages ship the same foundation card, the Metaskill Library keeps it once. Two different versions of a card are both kept and reported, so neither silently replaces the other.

## Finding the right one

```mermaid
flowchart LR
    I[Installed Skills] --> X[Index, built outside the model]
    X --> F[Finder]
    F -->|one short hint| M[Model]
    M -->|skill_find / open / read| F
```

The index lives in ordinary memory and costs no model context. When a message matches an installed Skill, the application can add one short hint. The model then opens the part it needs. "Use Skills" is a setting on each Agent.

## Skills in force

Sometimes you do not want to rely on a hint. You can put a Skill **in force**, which places its working rules in the conversation from the start.

You can set that for an Archetype, a project or a single chat. The nearest setting wins, so a chat can switch off something that its project switches on. It works for Local models and for Claude Code, Codex and OpenCode sessions.

## What a Skill cannot do

A Skill gives guidance, never permission. If it says "run the tests", the run still passes through the same [access level and approval](../Security.md) as any other.

**Status:** the Skill Library, search, hints and Skills in force are implemented in development builds. Live qualification of Skills in force is still under way, and a topic menu for browsing large packages is in development.

## Current development build

[![Skills settings showing installed SkillForge packages and discovery controls](../../assets/screens/skills.webp)](../../assets/screens/skills.webp)

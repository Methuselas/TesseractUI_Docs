# Archetypes: continuity of role

[AAA overview](Overview.md) · [Skills](../components/Skills.md) · [Teams](../Teams.md)

An Archetype describes a job: what the role is responsible for, how it works and what it regards as good work. It is separate from the Agent that does the job and from the model behind it.

## The catalogue

TesseractUI comes with eleven Archetypes.

| Area | Archetypes |
| --- | --- |
| Engineering | Software Engineering · Systems Architecture · Quality Assurance · Code Reviewer |
| Leadership | Development Lead |
| Education | Teacher · Tutor |
| Writing | Writer / Editor · Technical Writer |
| Research | Researcher · Analyst |

Choosing one is optional. An Agent without an Archetype works on its own instructions.

## Where you choose it

- **On an Agent**, as its default.
- **In a chat**, which can take a different one from the Agent's default, or none.
- **For a Team member**, so that one Agent can fill several roles in a [Team](../Teams.md).

The Archetype's text is added after the Agent's own saved rules. With a provider such as Claude Code or Codex, changing it starts a new provider session, because the running session has already been given the old role. Your exact conversation history remains.

[![Agent picker in a chat with the Code Reviewer Archetype](../../assets/screens/agent-picker.webp)](../../assets/screens/agent-picker.webp)

## What it is not

| Concept | Difference |
| --- | --- |
| Agent | Holds the environment, settings and permissions |
| [Avatar](Avatars.md) | A personal identity, still in design |
| Model | Supplies the reasoning |
| Skill | Supplies detailed know-how. A Skill can be put in force for an Archetype |

**An Archetype grants nothing.** It is governing text. It gives no Tools, no access and no authority.

## Archetype Memory

The longer-term idea is that a role can learn: useful, general lessons that stay with the job and are available to whoever does it next. Private conversations and confidential project material must not quietly become shared role knowledge, so this depends on the [Memory](../context/Memory.md) design and its rules on ownership and review.

**Status:** the catalogue and the choice per Agent, chat and Team member are implemented in development builds. Your own Archetypes and Archetype Memory are future work.

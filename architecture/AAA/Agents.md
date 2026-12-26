# Agents: continuity of work

[AAA overview](Overview.md) · [Exec](../Exec.md)

> The Agent is the application. The model is the engine of thought.

An Agent is a lasting working identity. It has a name, instructions, a Model, an access level, and choices about Tools, web access and Skills. Its Model is a setting. It is not what the Agent *is*.

An Agent goes on existing while no model is loaded, while work waits, and while a provider is unavailable.

## What belongs to an Agent

| Setting | Effect |
| --- | --- |
| Instructions | The Agent's own standing rules |
| Model | The [Local or provider Model](../inference/Model-Runtime.md) it thinks with |
| Default [Archetype](Archetypes.md) | The role it takes unless a chat chooses another |
| [Tool access](../Security.md) | Read only, Ask for Approval or Full access |
| Use [Skills](../components/Skills.md) | Whether it may look for installed know-how |
| Compaction point | For Local Models, how full the context gets before older material is condensed |

Some of these can be changed for a single chat, for example the access level and the Archetype.

## Fewer Agents, better used

You do not need a new Agent for each kind of task. A role is an Archetype, know-how is a Skill, and an Agent is a working environment. One development Agent can be an engineer in the morning and a reviewer in the afternoon.

## Permissions stay outside the text

Writing "you may do anything" in the instructions changes nothing. The Host reads the Agent's access setting, checks each operation when it happens, and takes no notice of what the text claims.

**Status:** implemented.

## Current development build

[![Agents settings list showing configured Agents and their Model bindings](../../assets/screens/agents.webp)](../../assets/screens/agents.webp)

[![Edit Agent screen with instructions, Model selection and Tool access](../../assets/TesseractUI_Agent_Settings.png)](../../assets/TesseractUI_Agent_Settings.png)

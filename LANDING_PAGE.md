# Landing page copy

**Editorial note:** This is modular website copy, not a claim that the target architecture is fully available. Use the public development badge consistently. Link the calls to action to the corresponding Markdown pages once the site is built. Do not add a Download button until an actual release exists.

## Hero

**Badge:** In development · Pre-alpha

# Amplify intelligence. Empower creativity. Build together.

TesseractUI is building a local-first AI environment where Agents, conversations, knowledge and capabilities can endure independently of the models that power them.

**Primary action:** Explore TesseractUI → [Project overview](README.md)

**Secondary action:** Discover the architecture → [Architecture](architecture/Overview.md)

## Our Mission

TesseractUI exists to amplify the strengths of artificial intelligence, compensate for its limitations, and foster ethical collaboration between humans and AI.

We promote accessibility, autonomy, transparency, mutual accountability, and the freedom to explore, create and contribute.

## Inside TesseractUI

**See the Workbench in action.** Real screenshots from the current desktop development build show conversations, Models, Agents, Skills, web search and runtime logs. [Open the screenshot showcase](https://methuselas.github.io/TesseractUI_Docs/#showcase). Screenshots are pre-alpha previews, not proof of release readiness.

## What makes it different?

### Keep the work. Change the engine.

An Agent is a durable working identity, not a model session. TesseractUI separates your working environment from the inference engine, with the goal of preserving continuity as models and providers change. In a recent development workflow, a Local model resumed and completed a repository investigation after a remote model reached its usage limit. This is an observed workflow, not a guarantee of universal provider compatibility.

### Context is a working set, not a lifetime limit.

Virtual Context Management is designed to keep exact historical evidence accessible while fitting the model-facing working context into finite resources.

### Let software do the mechanical work.

Inspired by AmigaOS, TesseractUI implements execution, resource ownership, storage and authorization in the runtime rather than asking a language model to simulate those mechanisms.

## Five independent building blocks

**Agent — the work.** A durable working environment with its own configuration and authority.

**Avatar — the self.** A planned personal identity with an authored origin and individual continuity.

**Archetype — the role.** A planned reusable job description, responsibilities and working standards, independent of personal identity and permissions.

**Model — the intelligence.** The engine responsible for reasoning, language and supported modalities.

**Skill — the competence.** Reusable guidance and knowledge selected when needed.

Together, these concepts make it possible to separate what the AI does, who it is intended to be, how it works, what it knows and what it is allowed to access.

[Meet the AAA architecture](architecture/AAA/Overview.md)

## A different way to handle context

**A bigger window isn't the whole answer.**

VCM manages four layers: active model context, a warm RAM cache, durable summaries and exact history. The original records remain authoritative. Summaries and indexes help find and present the right information without pretending that every token must stay resident forever.

[See how VCM works](architecture/Virtual-Context-Management.md)

## Build capabilities once. Reuse them everywhere.

Libraries provide reusable, versioned implementations. Tools expose authorized operations to Agents. Skills guide the approach. DataTypes provide a common way to understand artifacts. The runtime manages authority, execution and resources.

The planned independent SDK will enable contributors to build, test and share modular Libraries, supporting both built-in and dynamically hosted providers. Dynamic extension hosting is in architectural design, not an available feature.

[Libraries](architecture/Overview.md#responsibilities) · [Tools](architecture/Tools.md) · [Skills](architecture/Skills.md) · [DataTypes](architecture/DataTypes.md)

## Local-first, not local-only

Choose inference according to the work, your hardware and your budget. TesseractUI's Device architecture is designed to accommodate local model servers and remote providers without making the application itself dependent on one inference backend.

Provider integration and capability support are individually qualified. Remote inference may send context to the provider you select.

## Where development stands

TesseractUI is **not yet ready for public Alpha use**, but the project now uses its own development build for real software engineering work. Conversation Trash is complete, and the VCM stabilization and recent Tool improvements are integrated. Structured spreadsheet support is awaiting final qualification and integration. A reusable SDK and modular Library ecosystem, with built-in and dynamic extensions, are in architectural design. Reliable artifact delivery, broader Tool and provider qualification, tuning, Settings and server setup remain part of the road to Alpha. Persistent Avatars, Archetypes, unified Memory and Teams are longer-term design goals.

[Follow the roadmap](ROADMAP.md)

## Support the project — only if you want to

TesseractUI is intended to remain free and open source. No application subscription, no paid feature tiers and no obligation to donate.

If you find it useful and have something to spare, a voluntary contribution helps fund model access, API testing, development and hardware compatibility. If not, that's fine too.

[Buy me a coffee](https://buymeacoffee.com/Methuselas)

[<img src="assets/buy-me-a-coffee.png" alt="Buy me a coffee QR code" width="160">](https://buymeacoffee.com/Methuselas)

## Closing line

**The Agent is the application. The model is the engine of thought.**

---

## Website builder notes (not public copy)

Suggested section order: hero, mission statement, Workbench screenshot showcase, three differentiators, five concepts, VCM, capabilities, local/remote inference, development status, documentation links and optional support. Use the existing original application screenshots in `assets/`; label them as pre-alpha development builds. The diagrams in the architecture pages can be redrawn for the website. The optional donation link and owner-supplied QR code are included. Add actual download and external repository links when established. The approved README above can serve as the GitHub entry point; this page is the shorter website counterpart.

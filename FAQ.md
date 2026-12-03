# Frequently asked questions

[Project overview](README.md) · [Roadmap](ROADMAP.md)

## Can I download TesseractUI yet?

TesseractUI is in development, not public Alpha. This documentation introduces its design and development direction. A public download and setup guide will follow a usable release.

## Is this another chat frontend?

Chat is one interface to a broader Agent runtime. The distinguishing principle is that persistent work identity, execution, context, model inference and capabilities belong to separate parts of the system. See the [architecture](architecture/Overview.md).

## Is it free?

The application is intended to remain free and open source, without an application subscription or paid feature tiers. A user may still need to pay a model provider for API access or use their own hardware to run local inference. Donations are entirely optional. No license terms are declared by this documentation; those will be published by the project owner.

## Do I need an expensive GPU?

Not necessarily. Remote inference does not require a local GPU to run the model. Local inference requirements depend on weights, context, backend, quantization and other workloads. The project targets useful operation on consumer hardware, but no final minimum specification is announced yet. See [inference and hardware](guides/Inference.md).

## Does VCM give models infinite memory?

No. VCM manages finite active context and provides mechanisms for locating and qualifying older historical evidence. It does not guarantee that a model will find, understand or correctly use every relevant fact. [Learn more](architecture/Virtual-Context-Management.md).

## Can I change models without losing my work?

The Agent and durable work are separate from inference by design. In a recent development workflow, a Local model resumed and completed a repository investigation after a remote model reached its usage limit. Actual switching behavior depends on provider support and the relevant conversation/session constraints. The planned AAA Cast does not promise arbitrary mid-conversation migration of native provider sessions.

## What is the difference between an Agent, Avatar and Archetype?

The Agent provides work continuity and authority. The Avatar represents personal identity; the Archetype represents a role and its standards. Avatar and Archetype functionality is planned. [AAA overview](architecture/AAA/Overview.md).

## What is the difference between Tools, Skills and DataTypes?

Tools request executable operations. Skills provide knowledge and procedure. DataTypes recognize and process supported artifact formats. They cooperate without sharing the same authority or lifecycle.

## Does local-first mean nothing leaves my computer?

No. Selecting a remote provider may send that provider the context needed for inference. Tools that use external services also involve network access. Local ownership and explicit authorization are design principles, not a blanket promise of offline operation or absolute security.

## Can I permanently delete conversations?

Yes. Conversation Trash is complete in development builds. Deleted conversations go to Trash, where they can be restored, deleted permanently or removed with Empty Trash; conversations left in Trash are purged automatically after 30 days. Local recovery backups are distinct from active-data purge and may retain historical data.

## Can I use Teams or Avatars now?

No. Teams is a development skeleton, and Avatar/Archetype identity and the unified Memory design are not completed features.

## Can I contribute?

Interest, feedback and sharing the project are welcome. An independent SDK and modular Library ecosystem are in design to make focused contributions easier to develop, test and diagnose. The intended extension architecture requires Host-enforced resource authorization; community distribution and official endorsement are separate. Specific contribution, licensing and distribution instructions will be published when established. Financial support is optional, not a condition of using the application. If you would like to support development, [Buy me a coffee](https://buymeacoffee.com/Methuselas).

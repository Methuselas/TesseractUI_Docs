# Objectives, constraints and corrections

[Architecture](../Overview.md) · [Virtual Context Management](Virtual-Context-Management.md)

In a long conversation the most important message is often the oldest. TesseractUI lets you mark a message so that it does not fade as the chat grows.

| Mark | Meaning | How many |
| --- | --- | --- |
| **Objective** | This is the job | One at a time |
| **Constraint** | A rule for the whole chat, until you remove it | Up to eight |
| **Correction** | A change to the current job | Up to eight |

Marking is optional. Setting a new Objective replaces the old one and retires its Corrections. Constraints stay.

For Local models, the marked messages are kept in view and are quoted exactly when older context is condensed. They are your own words, not a summary of them. In a [Team](../Teams.md), an assignment becomes the member's Objective automatically.

## From a message to a tracked job

Behind the button is a small execution record that belongs to the application and not to the model:

- **Tasks** with dependencies, which the Agent can divide and reorder within your constraints.
- **Gates** that separate three things people often mix up: the Agent says that it is *complete*, a check *verifies* it, and you *accept* it.
- **Evidence** linked to the task and attempt that produced it.
- **A portable form**, so that an assignment or a review package can be exported and imported. Importing one starts nothing and gives no permission.

"The Agent said it was done" therefore never becomes "it was accepted".

**Status:** marking messages works in development builds. The tracked execution record is implemented for Local models, but its live qualification is not complete, so it should not be the only record of important work.

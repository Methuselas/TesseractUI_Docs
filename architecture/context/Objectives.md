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

An Agent can also correct its own plan: it can edit or withdraw tasks that it added. A withdrawn task stays in the history. Tasks that came with the assignment, and reviewed tasks, cannot be changed this way.

## Delegating to an Agent

By default only you create, assign and accept Objectives. You can hand parts of that to a chosen Agent. Each grant is separate and can be withdrawn, and leading a Team grants none of them.

| Grant | The Agent may | It still may not |
| --- | --- | --- |
| **Manage or create** | Create an unassigned Objective and move a delegated one through its lifecycle, including retrying a failed task | Assign work to itself, cancel, close, review or delete |
| **Review** | Read the assignment, attempts and recorded evidence, and record the verification or acceptance you designated it for | Decide work that was assigned to it |

At present these grants are made through the application's API; there is no screen for them yet.

**Status:** marking messages works in development builds. The tracked execution record is implemented for Local models, but its live qualification is not complete, so it should not be the only record of important work.

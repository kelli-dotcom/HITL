<!-- WARNING: This file is a template from the hitl-md specification repository. Copy it to your own repository root and customize it by replacing the placeholders below. -->

# Human-in-the-Loop Ledger (HITL.md)

This ledger documents the categories where AI coding agents must halt to consult the human collaborator, as well as the historical rulings that guide technical decisions, taste, scope, and trade-offs.

## Bring the human in for

<!-- Customize this list to specify when agents must stop and ask you before acting. -->
- **Changes of Direction:** Proposing architectural shifts or redesigning working systems rather than extending them.
- **Data Loss Risks:** Any command or operation that could destroy, reset, or wipe local/production databases, caches, or state.
- **New Dependencies:** Introducing new external libraries, third-party services, APIs, or SaaS integrations.
- **Destructive Deletion:** Deleting files, tests, or features that the agent did not create in the current session.
- **External Publishing:** Deploying code to production, publishing packages, or releasing artifacts.

## Rulings

<!--
Dated, append-only entries (newest on top). 
Each entry format:
### YYYY-MM-DD: [Short imperative title]
[1 to 3 sentences covering what was raised, what the human ruled, and the ruling's scope.]
-->

### YYYY-MM-DD: [Example Imperative Title]
This is a placeholder ruling. It explains what decision was raised, the verdict made by the human, and the scope of this ruling. Use this format for all future entries.

# Project State

Last updated: YYYY-MM-DD

Purpose: this file is the official memory of the project. A future contributor or agent should be able to read it, understand the current context, and resume work without rediscovering the project from scratch.

## 1. Project Vision

Summarize the project vision briefly.

If the project has a dedicated `VISION.md`, link to it here and avoid duplicating the full vision.

This section should answer only what future contributors must remember before resuming work.

## 2. Current State

- Active branch:
- Active pull request:
- Current environment:
- Current phase:
- Current status:
- Main blocker, if any:

## 3. Validated Architecture

List architecture decisions that have already been accepted.

Examples:

- source of truth;
- runtime or deployment model;
- data ownership;
- module boundaries;
- important integration contracts.

## 4. Completed Phases

Summarize completed phases or major milestones.

Keep this concise. Link to detailed documents when needed.

## 5. Current Phase

State the active phase and its exact boundary.

Include:

- goal;
- allowed changes;
- forbidden changes;
- validation required before moving on.

## 6. Next Phases

List expected upcoming phases.

For each phase, include:

- goal;
- prerequisites;
- expected validation gate.

If the project has a dedicated `ROADMAP.md`, link to it here and keep only the next relevant phases in this file.

## 7. Important Decisions

Record durable decisions that future contributors must know.

Examples:

- product scope;
- architecture choices;
- workflow decisions;
- accepted trade-offs.

## 8. Invariants

List things that must not be broken without explicit approval.

Examples:

- do not change a core contract without review;
- do not commit generated artifacts;
- do not start the next phase before validation;
- preserve compatibility guarantees.

## 9. Important Commands

List commands needed to validate or operate the project.

Examples:

```bash
make smoke
make test
```

## 10. Latest Validations

Record the latest meaningful checks.

Include:

- command;
- result;
- date;
- relevant commit.

## 11. Living Documents

List documents that must stay synchronized with project state.

Default:

- `README.md`;
- `PROJECT_STATE.md`;

Recommended when the project grows:

- `VISION.md`, when long-term mission needs its own home;
- `ROADMAP.md`, when future phases need their own home;
- data contracts, when applicable;
- architecture docs, when applicable;
- API docs, when applicable;
- runbooks, when applicable.

Document responsibilities:

- vision: why the project exists;
- roadmap: where the project is going;
- project state: where the project is now;
- README: how to understand, install, and use the project.

## 12. Quick Resume

Steps for a future contributor or agent:

1. Read `PROJECT_STATE.md`.
2. Check repository status.
3. Confirm active branch and pull request.
4. Read the phase-specific document.
5. Do not move to the next phase until the current phase is validated.

## 13. Status Footer Convention

Every project response should end with one short status footer.

Use one status only:

- `To do`: immediate next action;
- `Waiting`: waiting for validation, input, or external action;
- `In progress`: task currently being executed;
- `Done`: step closed.

This convention lets the project resume quickly without rereading the full conversation.

## Milestone Standard

Use this block when recording a durable milestone:

```markdown
### <Milestone Name>

- Milestone:
- Date:
- Commit:
- State:
- What changed:
- What did not change:
- Known risks:
- Next step:
```

## Milestone Log

### <Milestone Name>

- Milestone:
- Date:
- Commit:
- State:
- What changed:
- What did not change:
- Known risks:
- Next step:

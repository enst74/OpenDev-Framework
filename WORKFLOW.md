# Workflow

OpenDev projects move through small, explicit steps.

## 1. Start

The Product Owner defines:

- the goal;
- the current repository or project location;
- the active constraints;
- who fills each role.

The Execution Agent confirms the working context before changing files.

If the project has a `PROJECT_STATE.md`, the Execution Agent reads it before implementation. If the project does not have one yet, create it from `templates/PROJECT_STATE.md` when the project reaches a durable milestone.

## 2. Inspect

Before implementation, the Execution Agent checks:

- repository status;
- relevant files;
- existing conventions;
- tests or validation commands;
- generated files that should stay out of version control.

## 3. Plan

For Level 1 work, the Execution Agent can proceed directly.

For Level 2 or Level 3 work, the Architect Reviewer may challenge the approach before implementation. The Product Owner validates the direction.

## 3.5 Phase Gate

Projects can be divided into phases.

A phase gate is the explicit validation point between phases. At a phase gate:

- the current phase is summarized;
- relevant validation results are recorded;
- known risks are listed;
- the Product Owner validates whether the project can move forward.

Do not start the next phase until the Product Owner explicitly validates the current phase.

## 4. Branch

Use a dedicated branch for meaningful work.

Recommended branch names:

- `feature/<short-name>`;
- `fix/<short-name>`;
- `docs/<short-name>`;
- `migration/<short-name>`.

Keep one active implementation branch per task whenever possible.

## 5. Implement

The Execution Agent:

- keeps changes scoped;
- follows existing project style;
- avoids unrelated refactors;
- does not modify generated artifacts unless explicitly requested;
- preserves documented project invariants.

Use incremental changes. Prefer small commits that can be reviewed independently.

If a project has data contracts, keep them versioned and document compatibility rules before downstream work depends on them.

## 6. Validate

Run the smallest useful validation first.

Examples:

- documentation review for documentation-only changes;
- smoke tests for setup changes;
- targeted tests for local fixes;
- full validation for migration or architecture changes.

## 7. Commit

Commits should be small and descriptive.

Each commit should answer:

- what changed;
- why it changed;
- whether behavior changed.

Use atomic commits: do not mix unrelated documentation, infrastructure, and behavior changes unless the project explicitly needs them together.

## 8. Pull Request

A pull request should include:

- summary;
- validation performed;
- risks or follow-up items;
- any decision still needed from the Product Owner.

Draft pull requests are preferred while work is still being reviewed.

## 9. Handoff

When pausing or switching context, record:

- active branch;
- latest commit;
- open pull request;
- current status;
- next intended action;
- known risks.

This prevents lost context and duplicated work.

## 9.5 Status Footer

Every project response should end with a short status footer.

Use exactly one status:

```text
=========================================================
STATUS
=========================================================

🟢 To do:
(immediate next action)
```

or

```text
=========================================================
STATUS
=========================================================

🟡 Waiting:
(what is being waited on)
```

or

```text
=========================================================
STATUS
=========================================================

🔵 In progress:
(task currently being executed)
```

or

```text
=========================================================
STATUS
=========================================================

✅ Done:
(closed step)
```

The goal is quick workflow recovery. A future participant should be able to read the footer and know whether to act, wait, continue execution, or consider the step closed.

For durable milestones, update `PROJECT_STATE.md` using the milestone standard:

- milestone;
- date;
- commit;
- state;
- what changed;
- what did not change;
- known risks;
- next step.

## 10. Living Documents

Each project should identify its living documents.

Common living documents include:

- `README.md`: entrypoint and project overview;
- `PROJECT_STATE.md`: current state and handoff memory;

Recommended as projects grow:

- `VISION.md`: mission, long-term goals, and product philosophy;
- `ROADMAP.md`: future phases and planned direction;
- data contracts, when relevant;
- architecture docs, when relevant;
- API docs, when relevant;
- runbooks, when relevant.

Keep responsibilities separate:

- vision explains why the project exists;
- roadmap explains where the project is going;
- project state explains where the project is now;
- README explains how to understand, install, and use the project.

When a milestone changes project state, update `PROJECT_STATE.md`.

When setup or usage changes, update `README.md`.

When mission or long-term philosophy changes, update `VISION.md` or the project's equivalent vision document.

When future phases change, update `ROADMAP.md` or the project's equivalent roadmap document.

When a data contract changes, update the contract documentation and version.

## 11. Resume After Context Switch

When resuming after a context switch:

1. Read `PROJECT_STATE.md`.
2. Check repository status.
3. Confirm active branch and pull request.
4. Read the phase-specific document or contract.
5. Confirm whether the current phase has been validated.
6. Continue only inside the validated scope.

## 12. Code And Artifact Separation

Keep source code and generated artifacts separate.

General rules:

- source code, small manifests, and documentation can live in Git;
- generated datasets, build outputs, caches, archives, and local environments should usually stay out of Git;
- if generated artifacts are required to reproduce a result, document how to restore or regenerate them;
- never stage broad generated output accidentally.

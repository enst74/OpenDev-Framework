# Workflow

OpenDev projects move through small, explicit steps.

## 1. Start

The Product Owner defines:

- the goal;
- the current repository or project location;
- the active constraints;
- who fills each role.

The Execution Agent confirms the working context before changing files.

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
- does not modify generated artifacts unless explicitly requested.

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

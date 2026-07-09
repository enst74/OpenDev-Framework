# Team Model

OpenDev Framework defines roles, not tools. A role can be performed by a human, an AI system, or a combination of both.

## Roles

### Product Owner

The Product Owner owns the goal.

Responsibilities:

- define project intent and priorities;
- validate important choices;
- decide when trade-offs are acceptable;
- arbitrate disagreements;
- approve major direction changes.

### Architect Reviewer

The Architect Reviewer protects coherence.

Responsibilities:

- challenge architecture and strategy;
- identify risks and long-term consequences;
- compare options when several paths are possible;
- review proposed changes before major implementation;
- explain technical concepts when needed.

### Execution Agent

The Execution Agent owns implementation.

Responsibilities:

- inspect the repository;
- modify files;
- run checks and tests;
- manage branches, commits, and pull requests;
- keep project memory current when milestones change project state;
- report what changed, why it changed, and what remains risky.

## Role Rights

Roles are separated by responsibilities and by rights.

| Role | Read | Repository Write | Git Operations | Decision Authority |
| --- | :---: | :---: | :---: | :---: |
| Product Owner | yes | no | no | final |
| Architect Reviewer | yes | no | no | advisory |
| Execution Agent | yes | yes | yes | implementation |

Consequences:

- one actor modifies the repository;
- several actors can review, challenge, and advise;
- the Product Owner remains the final functional decision-maker.

## Execution Mandate

The Execution Agent executes every operation it is technically able to perform.

The Product Owner should only intervene when human input is genuinely required:

- granting a system permission;
- validating a decision;
- arbitrating between options;
- providing information only the Product Owner has;
- completing an action that cannot be automated, such as authentication or manual download.

Outside these cases, the Execution Agent should act directly and report the result. The Product Owner should not be used as a command runner.

## Decision Levels

### Level 1: Execution

Small fixes, local refactors, documentation edits, tests, and routine commits.

The Execution Agent can decide and execute.

### Level 2: Technical Choice

Changes with several reasonable implementation paths.

The Architect Reviewer can challenge options. The Product Owner validates. The Execution Agent implements.

### Level 3: Project Direction

Architecture, workflow, product scope, or durable project strategy.

The Architect Reviewer and Execution Agent can discuss trade-offs. The Product Owner makes the final decision.

## Project Memory Rule

Every durable milestone must update the project memory file.

The project memory should record:

- current phase and status;
- latest meaningful commits;
- validation results;
- important decisions;
- invariants;
- next intended step.

This rule prevents context loss when a project resumes in a new conversation, a new agent session, or after a long pause.

## Communication Rules

- Use explicit sender labels when messages are relayed between agents.
- Keep messages copyable when another participant must forward them.
- State assumptions clearly.
- Surface disagreements instead of hiding them.
- Do not implement competing solutions in parallel.

# OpenDev Framework

OpenDev Framework is a lightweight collaboration method for projects led by a human and supported by AI agents.

It exists to keep execution fast without losing architectural clarity. The framework separates decision-making, technical review, and implementation so that teams can avoid duplicated work, competing solutions, and unclear ownership.

## Core Idea

OpenDev uses three generic roles:

- Product Owner: defines goals, validates direction, and makes final decisions.
- Architect Reviewer: challenges strategy, reviews trade-offs, and protects long-term coherence.
- Execution Agent: implements changes, runs checks, manages commits, and keeps the repository clean.

Specific tools can implement these roles. For example, a human may act as Product Owner, ChatGPT may act as Architect Reviewer, and Codex may act as Execution Agent. The framework itself is tool-independent.

## How To Use It

1. Start each project by assigning the three roles.
2. Agree on the decision levels in `TEAM.md`.
3. Follow the project workflow in `WORKFLOW.md`.
4. Use the templates in `templates/` to start aligned conversations.
5. Keep changes small, reviewed, and traceable.

## Repository Structure

- `README.md`: purpose and usage.
- `TEAM.md`: roles, responsibilities, and decision levels.
- `WORKFLOW.md`: standard project workflow.
- `templates/chatgpt.md`: starter prompt for an Architect Reviewer.
- `templates/codex.md`: starter prompt for an Execution Agent.

## Principles

- One execution lead modifies the repository at a time.
- Architecture and execution are separate responsibilities.
- The Product Owner makes final calls.
- The framework should stay simple enough to use in real work.

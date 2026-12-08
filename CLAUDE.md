# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository (`paypal-payment-service`) has no application code, build system or tests yet, and no commits. It only has [GitHub Spec Kit](https://github.com/github/spec-kit) scaffolding (v1.4.2, Claude integration, `sh` scripts). The language, framework, build/lint/test commands and architecture are still undecided. They will come out of the Spec Kit plan phase. When they exist, update this file with the real commands and architecture.

## Development workflow: Spec Kit (spec-driven development)

New work goes through the Spec Kit skills in `.claude/skills/speckit-*`, in this order (see `.specify/workflows/speckit/workflow.yml`):

1. `/speckit-constitution`: fill in the project principles. `.specify/memory/constitution.md` is still the unfilled template, so do this first.
2. `/speckit-specify <description>`: creates `specs/NNN-<short-name>/spec.md`. Feature numbering is sequential, a 3-digit prefix after the highest existing `specs/` directory.
3. `/speckit-clarify` (optional): resolves gaps in the spec.
4. `/speckit-plan`: writes `plan.md` and its design artifacts. The spec should be approved before this step.
5. `/speckit-tasks`: writes a dependency-ordered `tasks.md`. The plan should be approved before this step.
6. `/speckit-analyze` (optional): checks spec, plan and tasks against each other without changing them.
7. `/speckit-implement`: works through `tasks.md`. `/speckit-converge` adds any remaining unbuilt work back into `tasks.md`.

Key mechanics:
- The active feature directory is resolved from the `SPECIFY_FEATURE_DIRECTORY` env var, or else from `.specify/feature.json` (machine-local and gitignored). The scripts in `.specify/scripts/bash/` (`common.sh`, `check-prerequisites.sh`, `setup-plan.sh`, `setup-tasks.sh`, `create-new-feature.sh`) do this lookup; the skills call them.
- Templates for spec, plan, tasks, checklist and constitution are in `.specify/templates/`. Edit those files to change how generated artifacts look.
- Once the constitution is filled in, it overrides other practices. Plans and implementations must follow it.

### Rules
1. Spec Kit owns feature specifications and plans.
2. pstack may review designs and implement approved tasks.
3. Do not create competing plans or specifications.
4. Do not silently modify approved requirements.
5. If a design conflict is found, report it before coding.
6. Every implementation must be verified against
   acceptance criteria and automated tests.
7. No automatic production deployment.
   
# PayPal Payment Service

## Technology
- Python 3.12+
- FastAPI
- SQLAlchemy 2
- PostgreSQL
- Alembic
- Pytest
- Docker Compose

## Development Workflow
- Spec Kit owns specifications, plans and tasks.
- pstack reviews designs and implementation quality.
- Claude Code implements approved tasks.
- Use test-first development for payment logic.
- Never silently modify approved specifications.

## Payment Safety
- Sandbox only.
- Never expose PayPal Client Secret.
- Never trust client-provided payment amounts.
- Verify all incoming PayPal webhooks.
- Ensure idempotent payment operations.
- Never mark a payment successful without
  trusted provider evidence.
- Do not deploy to production.


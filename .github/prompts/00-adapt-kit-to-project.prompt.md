---
description: STEP 0. Scan the whole codebase (storefront, back-office, API, DB, infra) and adapt this kit (workflows, instructions, agents, skills, env template) to the real stack.
agent: agent
---

Goal: tailor this kit to the real project so every other prompt, agent and workflow matches the actual code. Run this first, and again whenever the stack changes.

## Phase 1 - Scan (read-only)
Scan the entire repository, including every app (storefront, back-office, API, shared packages, infra, scripts). For monorepos or multiple repos/folders, list each app separately with its path.

Collect, with `path:line` evidence:
- Languages, frameworks, runtime versions, package managers, build tools, lockfiles.
- For each app: root folder, how to install, lint, type-check, test, build, and start it (read the real scripts/config; do not guess).
- Database engine and version, ORM/migration tool, migration folder, how tests get a DB.
- API style, OpenAPI presence, auth mechanism, payment provider, email provider, file/image storage.
- Existing tests and test tools, existing CI, Docker/compose files, deploy target (PaaS, VM, containers, cloud), hosting hints.
- Required environment variables (names only, never values).

Write the result to `docs/reports/00-project-map.md`, including a Mermaid diagram and a list of unknowns.

## Phase 2 - Ask only what the code cannot answer
Ask me a short list of questions (deploy target, staging URL, payment provider mode, hosting, branch strategy) only for facts you could not determine. Continue with sensible defaults for anything I leave unanswered, and mark them `TODO(owner)`.

## Phase 3 - Adapt the kit (edit kit files only)
Edit only these kit files; NEVER modify application source code, migrations, or real `.env` files:

1. `.github/workflows/ci.yml`: replace the auto-detect steps with exact steps for the real stack. Use one job per app (or a matrix) with the correct `working-directory`, runtime versions, cache settings, the project's real lint/type-check/test/build commands, and the correct DB service container and `DATABASE_URL`. Remove steps for stacks that do not exist.
2. `.github/workflows/codeql.yml`: set `language` to exactly the languages present, with the correct build mode.
3. `.github/workflows/dependency-review.yml` and `secret-scan.yml`: keep; adjust only if the repo setup requires it.
4. `.github/workflows/e2e-staging.yml`: use the project's real E2E tool, folder, and install commands; if no E2E exists yet, keep a placeholder and add a TODO.
5. `.github/workflows/deploy-production.yml`: implement the real deploy steps if they can be determined from the repo; otherwise leave clearly marked `TODO(owner)` steps. Keep the manual trigger and the `production` environment approval. Never add real secrets.
6. `.github/dependabot.yml`: keep only the ecosystems and directories that exist, one entry per app folder.
7. `.env.example`: align variable NAMES with what the code actually reads (no values, no secrets).
8. `.github/copilot-instructions.md`: fill in the "Project facts" section at the bottom (stack, app paths, commands, DB, API, payment provider, deploy target). Keep all existing rules.
9. `.github/agents/*.agent.md` and `.github/skills/*/SKILL.md`: add a short "Project specifics" section at the end of each with the concrete tools and paths to use (for example the test runner, E2E tool, migration tool, OpenAPI location). Do not remove existing guidance.
10. `docs/test-strategy.md`, `docs/go-live-runbook.md`: replace generic tool names and commands with the project's real ones where known.

## Phase 4 - Verify and report
- Validate YAML syntax of every edited workflow and check for errors.
- Confirm each command used in CI exists in the project scripts/config.
- Produce `docs/reports/00-kit-adaptation.md`: a table of every kit file changed, what changed and why, followed by remaining `TODO(owner)` items and open questions.

## Rules
- Ground everything in actual files; mark anything unverified as ASSUMPTION.
- No secrets, tokens or personal data in any file.
- Do not run deployments, migrations, or anything against production.
- Keep all kit files in English.

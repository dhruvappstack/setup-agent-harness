---
name: setup-agent-harness
description: Set up or audit a repository for coding agents (instructions, verification, hooks, skills, agents, evals, CI). Use when asked to set up, bootstrap or audit the agent harness.
---

# Set up the agent harness for this repository

Work in phases. Never assume the stack: read it from the files.

## Rules
- Do not change application code, delete files or weaken tests.
- If a harness file already exists, propose a diff. Do not overwrite it.
- Only write commands that you found in the repo or ran successfully. Mark anything else `TODO`.
- Never put secrets in any file. Do not push, merge or deploy.
- Follow the current Copilot CLI docs if a format below is rejected.

## Phase 1: Discover (read only)
Report:
1. Languages, frameworks, package managers and each project folder.
2. Real build, lint, type-check and test commands (package.json, pom.xml, build.gradle, Makefile, CI files and so on).
3. Existing instructions, hooks, CI and tests, and the gaps.
4. Risky areas: auth, payments, migrations, release signing, infrastructure.

Run the commands to get a baseline. Record what already fails.

## Phase 2: Plan
Show the files you will create and ask at most 3 questions. Wait for approval.

## Phase 3: Build
1. `AGENTS.md` (under 60 lines): repo map, commands, conventions, what needs human approval, definition of done.
2. `.github/instructions/<area>.instructions.md`: one per stack, with `applyTo` globs in frontmatter. Only rules a linter cannot enforce.
3. `scripts/verify.sh`: runs checks for changed areas only, exits non-zero on failure, and fails clearly if a required tool is missing. Run it.
4. `.github/hooks/verify.json`:
   `{"version":1,"hooks":{"agentStop":[{"type":"command","bash":"./.github/hooks/verify.sh","timeoutSec":900}]}}`
   The script runs `scripts/verify.sh`, sends logs away from stdout, and prints `{}` on success or `{"decision":"block","reason":"<last 60 lines>"}` on failure. Make both scripts executable. Add a `powershell` entry if the team uses Windows.
5. `.github/skills/fix-bug/SKILL.md`: reproduce with a failing test, make the smallest fix, verify, open a PR with root cause and evidence. Stop if it cannot be reproduced.
6. `.github/skills/add-feature/SKILL.md`: acceptance criteria, plan, tests, code, verify.
7. `.github/agents/reviewer.agent.md` and `security.agent.md`: review only, report findings with file and line, no edits.
8. `evals/`: 5 tasks drawn from git history. Each has a starting commit, a prompt and an automated pass check. Add a README on how to run them in a throwaway worktree.
9. CI workflow: run `scripts/verify.sh` on every PR. Add a nightly job with the security scanners that fit this stack, plus accessibility checks if there is a UI. Pin versions and use least privilege.

## Phase 4: Make the proof stronger (propose, do not add without approval)
Suggest where property-based tests, mutation testing, contract tests or UI flow tests would pay off most.

## Phase 5: Self-healing (propose only)
Describe how to turn this project's error or crash reports into issues that the fix-bug skill can take. A human reviews every PR.

## Finish
Break one check on purpose in a temporary file, confirm that verify.sh and the hook catch it, then remove the file. Report what was created, what passed, what failed and every `TODO`.

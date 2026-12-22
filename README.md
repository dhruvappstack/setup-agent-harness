# setup-agent-harness

A skill for GitHub Copilot CLI that sets up, or audits, a repository for coding agents. It reads the project's stack first, shows a plan, and waits for your approval before creating files.

## What it can set up

- Agent instructions (`AGENTS.md` and path-specific rules)
- One verification script, used by you, the agent and CI
- A hook that sends failures back to the agent
- Skills for bug fixes and features, plus review-only agents
- Starter evals from your git history
- CI checks and nightly scans

## Install

From this folder:

```bash
mkdir -p ~/.copilot/skills/setup-agent-harness
cp SKILL.md ~/.copilot/skills/setup-agent-harness/
```

On Windows, copy `SKILL.md` to `%USERPROFILE%\.copilot\skills\setup-agent-harness\`.

## Use

Open Copilot CLI in your repository, on a new branch, and run:

```
/setup-agent-harness
```

## Requirements

- GitHub Copilot CLI
- Git
- Your project's own build and test tools
- `jq`, if the generated hook script uses it

## Safety

Review all generated scripts, hooks and workflows before committing them. They run commands on your machine or in CI.

## Status

Early version. It has not yet been tested across real projects, so feedback is welcome.

## Contributing

1. Try the skill on a project.
2. Open an issue with the stack, what you expected and what happened. Remove secrets and private code first.
3. Send a small pull request that changes one thing, and say how you tested it.

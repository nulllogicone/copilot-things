# Copilot Things

This repository contains generic, reusable GitHub Copilot customizations for VS Code:

- Workspace instructions
- File-scoped instruction files
- Custom agents for focused workflows

The goal is to keep guidance organized, discoverable, and easy to reuse across projects.

## What Is In This Repo

- `.github/copilot-instructions.md`
	Shared high-level guidance for the whole workspace.
- `.github/instructions/*.instructions.md`
	File-pattern-specific guidance (for example app code, testing, infrastructure, and observability).
- `.github/agents/*.agent.md`
	Custom specialist agents you can invoke in chat.

## Included Custom Agents

- `implementation-planner`
	Creates implementation plans and technical specs.
- `test-specialist`
	Focuses on tests, coverage gaps, and testing quality.
- `readme-specialist`
	Focuses on README and documentation improvements.

## How To Use

1. Copy the files from .github folder to your repo in VS Code.
2. Open Copilot Chat.
3. Ask a normal question, or invoke a custom agent directly.

Example prompts:

```text
@implementation-planner Create a step-by-step plan for adding retry logic to queue processing.
@test-specialist Suggest missing unit tests for my service layer.
@readme-specialist Rewrite this README to be clearer for open source users.
```

## How Instructions Are Applied

- Workspace instructions apply broadly to the repository.
- File-scoped instructions are applied when files match their `applyTo` patterns.
- Agent descriptions act as discovery metadata, so clear descriptions improve auto-selection.

## Notes

- These are intentionally generic templates.
- Copy or adapt these files into your own repositories as needed.
- Keep instruction and agent descriptions specific so Copilot can route tasks accurately.

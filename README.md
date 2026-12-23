# Agent Instructions – Usage Guide
[//]: # (DO NOT EDIT LOCALLY — this file is maintained in the agent-instructions repo and synced.)

This repo holds reusable, layered instructions for AI agents.
`AGENTS.GLOBAL.md` routes agents to the appropriate topic-specific files.

## Repository Setup

Choose one method for `.agents/` and run the commands from the project root.

### Shared instructions (Git subtree)

Use a subtree to include the instructions in the project repository.

    git remote add agent-instructions git@github.com:tristanbrown/agent-instructions.git
    git fetch agent-instructions
    git subtree add --prefix=.agents agent-instructions main --squash

### Local-only instructions (independent clone)

To keep the instructions out of the project's remote, add these rules to the project's root `.gitignore` before setup.

    /.agents/
    /AGENTS.md
    /AGENTS.PROJECT.md

Ignore rules do not affect files Git already tracks. If you're switching from a subtree, remove it from the parent repository before cloning.

Clone the instructions into a new or empty `.agents/` directory.

    git clone git@github.com:tristanbrown/agent-instructions.git .agents

If the parent repository has an `agent-instructions` remote you no longer need, remove it from the project root.

    git remote remove agent-instructions

### Project instruction files

For either method, copy only the missing starter files to the project root and customize `AGENTS.PROJECT.md`.

    cp .agents/templates/root-agents.template.md AGENTS.md
    cp .agents/templates/project-agents.template.md AGENTS.PROJECT.md

Before creating `AGENTS.LOCAL.md`, add this root-anchored rule to the project's root `.gitignore`:

    /AGENTS.LOCAL.md

Verify that the rule applies and that `AGENTS.LOCAL.md` is not already tracked:

    git check-ignore -v --no-index AGENTS.LOCAL.md
    git ls-files -- AGENTS.LOCAL.md

The second command must produce no output.

## Update in an existing project

### Git subtree

    git fetch agent-instructions
    git subtree pull --prefix=.agents agent-instructions main --squash

### Independent clone

    git -C .agents pull --ff-only

## Notes
- Projects also define `AGENTS.PROJECT.md` for repo-specific rules.  
- The root `AGENTS.md` is only a portable hook to `.agents/AGENTS.GLOBAL.md`.
- `AGENTS.GLOBAL.md` owns routing and precedence. It always routes agents through the project's `AGENTS.PROJECT.md` and optional `AGENTS.LOCAL.md`.
- Files under `.agents/templates/` are inactive templates. Codex does not recognize their template filenames as project instruction files by default.

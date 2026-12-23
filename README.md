# Agent Instructions – Usage Guide
[//]: # (DO NOT EDIT LOCALLY — this file is maintained in the agent-instructions repo and synced.)

Keep `AGENTS.md` and `AGENTS.PROJECT.md` under version control in the project repository. Choose how to install the shared instructions in `.agents/`.

- [Git subtree](#git-subtree) shares the instructions with everyone who clones the project.
- [Independent clone](#independent-clone) keeps `.agents/` local to your workspace.

Run all commands from the project root.

## Configure `.gitignore`

For **both methods**, add this rule to the project's root `.gitignore` before creating `AGENTS.LOCAL.md`.

    /AGENTS.LOCAL.md

For an **independent clone**, also add this rule before setup.

    /.agents/

Ignore rules have no effect on tracked files. Verify that Git ignores `AGENTS.LOCAL.md` and that the project doesn't already track it.

    git check-ignore -v --no-index AGENTS.LOCAL.md
    git ls-files -- AGENTS.LOCAL.md

The first command should show the matching rule. The second must produce no output.

## Git subtree

**Install**

    git remote add agent-instructions git@github.com:tristanbrown/agent-instructions.git
    git fetch agent-instructions
    git subtree add --prefix=.agents agent-instructions main --squash

**Update**

    git fetch agent-instructions
    git subtree pull --prefix=.agents agent-instructions main --squash

## Independent clone

**Install**

Clone into a new or empty `.agents/` directory. If you're switching from a subtree, remove it from the parent repository first.

    git clone git@github.com:tristanbrown/agent-instructions.git .agents

If the parent repository has an `agent-instructions` remote you no longer need, remove it from the project root.

    git remote remove agent-instructions

**Update**

    git -C .agents pull --ff-only

## Set up project instructions

Codex doesn't load the starter templates under their original filenames. After either installation, copy only the files missing from the project root.

    cp .agents/templates/root-agents.template.md AGENTS.md
    cp .agents/templates/project-agents.template.md AGENTS.PROJECT.md

- If you already have an `AGENTS.md`, check that it routes agents to `.agents/AGENTS.GLOBAL.md` when present and falls back to `AGENTS.PROJECT.md` and optional `AGENTS.LOCAL.md` otherwise.
- Customize `AGENTS.PROJECT.md` with project-specific rules.
- Optionally, create `AGENTS.LOCAL.md` for rules specific to your workspace.

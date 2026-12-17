# CLAUDE.md

@AGENTS.md

The import above is the shared guidance for every agent. Read it first. This file only adds what is specific to Claude Code; anything that holds for every agent belongs in `AGENTS.md`.

## Skills

The `add-project` skill handles requests such as `Add https://github.com/example/project to the list` and "Add" issues. `.claude/skills/add-project` is a symbolic link to `.agents/skills/add-project`, so there is a single copy to edit.

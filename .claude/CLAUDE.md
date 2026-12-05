# agent-kit

A Claude Code plugin: skills, read-only reviewer subagents and hooks that work on any software project, in Python or TypeScript. This repo is the product. It is not part of any application.

## Layout

- `.claude/CLAUDE.md`: this file. It guides work on the kit itself and is not shipped to projects that use the kit.

- `.claude-plugin/plugin.json`: the manifest. The `name` is the prefix users type: `/agent-kit:<skill>`.
- `.claude-plugin/marketplace.json`: the catalogue entry that lets projects install this repo.
- `skills/<name>/SKILL.md`: one procedure per skill.
- `agents/<name>.md`: one reviewer per file.
- `hooks/hooks.json`: hooks that apply wherever the plugin is enabled. Not present yet.

## How this repo reaches its users

Projects install this plugin from this Git repository. The manifest sets no `version`, so Claude Code uses the commit as the version. **Every commit on the default branch is a release that reaches every consuming project at its next session.**

- Never commit unfinished work to the default branch. Work on a branch.
- Test a branch from inside a real project with `claude --plugin-dir <path to this repo>`.
- Merge only when the change works there.

## Verify a change

1. `claude plugin validate .` must end with `Validation passed with warnings`. The only expected warnings are the two that say no version is specified. Any other warning is a failure.
2. In a running session, `/reload-plugins`, then invoke the changed skill on a real task in a real project.

## Rules for everything in this repo

1. **No project facts.** No project names, paths, commands or folder layouts. A skill reads those from the Project profile in the consuming project's `CLAUDE.md`. If a needed fact is missing there, the skill says which one and stops.
2. **One procedure per skill.** If a skill needs the word "also", it is two skills.
3. **The description is the trigger.** Put the use case first, in plain words. Claude decides from the description alone whether to load the skill.
4. **Every skill ends with "Done when".** A short list a reader can check.
5. **Reviewers do not edit.** A subagent here gets `Read, Grep, Glob` and nothing else, and reports findings with file and line.
6. **Plugin subagents ignore `permissionMode`, `hooks` and `mcpServers`.** Do not rely on those fields here. Ship hooks in `hooks/hooks.json`.
7. **Do not add a `version` field.** Adding one freezes every consumer on that version until it is changed. Say what changed in the commit message.
8. **Check current Claude Code docs before using a field or command.** Formats change.

## Notes for this repo

Design notes, decisions and plans for the kit live in the `agent-kit` folder of the Obsidian vault, not here. Start at its `00-index.md`. This repo holds only what a user of the kit reads: `README.md` and the files Claude Code loads.

## Project profile

- Verify: `claude plugin validate .`
- Rebuild: none
- Layer order: none
- Notes folder: `agent-kit`
- Reference: none
- Release: none. Every commit on the default branch is the release.
- Git: default branch `main`. Remote: `origin`. Direct commits to the default branch: not allowed. Never stage: none. Conventions: none.
- Docs: pages in `README.md` only. Check: none. Generate: none. Stale: none. Conventions: the **What is in it** table in `README.md` lists every skill and reviewer, and is updated in the same commit that adds or changes one.

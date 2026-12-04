# agent-kit

Skills and read-only reviewers for building Python services with Claude Code. Nothing in here knows about any one project.

## What is in it

| Kind | Name | Use it to |
| --- | --- | --- |
| Skill | `plan-change` | Write a short plan, with assumptions marked, before a multi-file change |
| Subagent | `scope-guard` | Review that plan against the project's intent, decisions and build order |

## Use it in a project

Run these two lines once in the project's folder. Replace `YOUR-GITHUB-NAME`.

```
claude plugin marketplace add YOUR-GITHUB-NAME/agent-kit --scope project
claude plugin install agent-kit@agent-kit-catalog --scope project
```

They write the project's `.claude/settings.json`. Commit that file. Everyone else who clones the project runs only the second line.

Inside a Claude Code session, one line does the same for you alone:

```
/plugin install agent-kit --marketplace YOUR-GITHUB-NAME/agent-kit
```

Skills are invoked as `/agent-kit:<skill-name>`.

## Stay up to date

This plugin sets no version, so every commit on the default branch is a release. To receive releases automatically, add `"autoUpdate": true` to the project's marketplace entry:

```json
{
  "extraKnownMarketplaces": {
    "agent-kit-catalog": {
      "source": { "source": "github", "repo": "YOUR-GITHUB-NAME/agent-kit" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "agent-kit@agent-kit-catalog": true
  }
}
```

To update by hand: `claude plugin update agent-kit@agent-kit-catalog --scope project`.

## What the project must supply

The kit holds procedures. The project holds facts. Each skill reads a **Project profile** section in the project's `CLAUDE.md`:

```markdown
## Project profile

- Verify: `<the one command that proves a change works>`
- Rebuild: `<the command that rebuilds from zero>`
- Layer order: `<which folders may call which>`
- Notes folder: `<name of the notes folder added to the session>`
```

The notes folder is expected to contain `00-index.md`, `intent.md`, `decisions/` and `plans/`.

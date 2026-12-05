# agent-kit

Skills and read-only reviewers for building software with Claude Code: planning, documentation, code descriptions and releases. Nothing in here knows about any one project.

## What is in it

| Kind | Name | Use it to |
| --- | --- | --- |
| Skill | `take-stock` | Establish what is actually built before planning or building. Writes a dated state note |
| Skill | `plan-change` | Write a short plan from that state, with assumptions marked, before a multi-file change |
| Skill | `check-library` | Check a library's current documentation before writing code that calls it. Uses the Context7 server if the session has one |
| Skill | `record-decision` | Record a settled choice between real alternatives as a numbered decision note |
| Skill | `write-doc` | Write one new documentation page for one reader, with every fact read from the code |
| Skill | `sync-docs` | Bring the documentation up to date at the end of a change |
| Skill | `describe-code` | Write the docstrings, field and parameter descriptions, route summaries and TSDoc comments that reference pages are generated from. Python and TypeScript |
| Skill | `note-change` | Write one change record per effect a reader can notice, at the end of a change |
| Skill | `commit-change` | Stage and commit one finished change, file by file, with a message that follows the seven rules of a good commit message. Runs when you ask for a commit |
| Skill | `open-pull-request` | Push the current branch and open a pull request with the GitHub CLI, with a four-part description. Runs only when you type it, waits for your yes before it pushes, and never merges |
| Skill | `write-release-notes` | Write the release notes page for one version from its change records |
| Skill | `cut-release` | Prepare a release: check, compile records, set the version, tag locally. Runs only when you type it, and never pushes |
| Subagent | `release-reviewer` | Judge whether a release is ready and report what blocks it. Read-only |
| Subagent | `docs-auditor` | Compare the documentation with the code and report the differences. Read-only |
| Subagent | `api-reviewer` | Review routes and service functions for layering, access, contract and scaling. Read-only |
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
- Docs: pages in `<folder>`. Check: `<command>`. Generate: `<command>`. Stale: `<command>`. Conventions: `<page>`.
- Reference: standards in `<page>`. Lint: `<command>`. Types: `<command>`.
- Release: records in `<folder>`. Conventions: `<page>`.
- Git: default branch `<name>`. Remote: `<name>`. Direct commits to the default branch: `<allowed or not allowed>`. Never stage: `<paths or patterns, or none>`. Conventions: `<page, or none>`.
```

| Line | Read by |
| --- | --- |
| Verify, Notes folder | Every skill |
| Layer order | `plan-change`, `api-reviewer` |
| Docs | `write-doc`, `sync-docs`, `docs-auditor`, `open-pull-request` (optional) |
| Reference | `describe-code` |
| Release | `note-change`, `write-release-notes`, `cut-release`, `release-reviewer`, `open-pull-request` (optional) |
| Git | `commit-change`, `open-pull-request` |

A command may be given as `none`. A skill whose line is missing says so and stops, so a project adopts these one at a time.

The Git line has five parts. The default branch is the branch that pull requests merge into. The remote is the one that branches are pushed to. Direct commits to the default branch are `allowed` or `not allowed`. Never stage lists paths or patterns that must not be committed, beyond the secrets and local-settings files that are always refused. Conventions names a page that gives the form of issue references, any rule for pull request titles, and whether pull requests open as drafts; `none` uses the skills' defaults.

A skill marked optional beside a line works without that line and says in its output that the project has none.

`open-pull-request` needs the GitHub CLI, signed in, and a remote on GitHub. The Git line binds `commit-change` and `open-pull-request`. `cut-release` makes its release commit on the default branch whatever the line says, and only you can start it.

The notes folder is expected to contain `00-index.md`, `intent.md`, `decisions/` and `plans/`. `take-stock` adds `state/`. A `reference/` folder with one card per library is optional; `check-library` reads it when present.

`check-library` works best with the Context7 server connected. Add it to the project's `.mcp.json`:

```json
{
  "mcpServers": {
    "context7": { "type": "http", "url": "https://mcp.context7.com/mcp" }
  }
}
```

---
name: open-pull-request
description: Push the current branch and open a pull request for it with the GitHub CLI, with a four-part description. Run only when the user types it. It waits for a yes before it pushes, never force-pushes and never merges.
argument-hint: [add "draft" to open as a draft; add anything a reviewer should look at first]
disable-model-invocation: true
---

Open a pull request for the current branch: $ARGUMENTS

Follow these steps in order. Stop at the first step that fails, and say why. Nothing is pushed before the user says yes.

## 1. Read the project profile

Open the project's `CLAUDE.md`, which is at the project's root or in its `.claude` folder, and read the **Project profile** section.

- **Verify**, **Notes folder** and **Git** are required. If one is missing, say which and stop. The Git line gives the default branch, the remote and the conventions page. If the conventions page is not `none`, read it.
- **Docs** and **Release** are optional for this skill. Note which of them the profile has, and from them the docs folder and the records folder.

## 2. Check the preconditions

Check these in order. Stop at the first one that fails, and give that one's reason:

1. The current branch is not the default branch.
2. No tracked file is modified or staged. If one is, list them, say to commit first, and stop. Untracked files do not stop this skill. Note them for step 6.
3. The branch has at least one commit that the default branch lacks.
4. The remote named on the Git line exists in this repository.
5. That remote is on GitHub. Run `gh auth status`. If the remote's host is not among the hosts it lists, say that this skill opens pull requests on GitHub only and that the GitHub CLI knows no account on that host, and stop.
6. The GitHub CLI is signed in to that host. If `gh auth status` reports a problem for it, say that the GitHub CLI is not signed in, show what it printed, and stop.

## 3. Run the verify command

Run it on the branch as it stands. If it fails, stop and show what failed.

## 4. Look for an existing pull request

Run `gh pr list --head <branch> --state open --json url`.

If it lists a pull request, this branch already has one. Show its link and the commits that a push would add to it. Wait for the user to say yes. Then push as in step 7, report the link and stop. Do not change its title or its description.

## 5. Write the title and the description

Read the commits on the branch that the default branch lacks, and the changes they make.

**Title.** One line, by the rules for the subject of a commit message: a command that completes "If applied, this pull request will ...", a capital first letter, no full stop at the end, 72 characters at most. If the branch has one commit, use its subject. If the conventions page gives a rule for titles, follow it.

**Description.** Keep it short: a reviewer should read all of it in under a minute. State what is changing and what it does. Leave out what was missing before, the history of the work, and how the work was done.

Four parts, under these headings, in this order. No part is longer than three bullets or three sentences:

1. **What changed and why.** What is added, changed or removed, and what it does. One bullet per thing. Give the reason in a clause, and only when it is not obvious.
2. **How it was verified.** One line for the verify command and its result from step 3. One line for anything else that was run in this session. One line for what was not verified. State only what was run.
3. **Documentation and change records.** The names of the pages under the docs folder and the records under the records folder that this branch changed, or "none". If the profile has no Docs line or no Release line, say so in a few words.
4. **Look at first.** What the user gave in the arguments, then anything risky or unfinished, one line each. If there is nothing, say so.

Put issue references at the end of the description, in the form the conventions page gives. With no conventions page, write one line per issue: `Resolves: #123`. Reference only issues that the arguments, the user or the commits name.

## 6. Check, show and wait

The title and the description are public. They must not contain:

- a path on this machine: a home folder, a user name inside a path, a temporary folder
- a reference to the notes folder: its name used as a place, a path into it, or the file name of a note
- text copied from a note

Where the notes folder has the same name as the project, the name may appear when it means the project.

This skill has no rule of its own about attribution text. If Claude Code's instructions for this session give text to end pull request descriptions with, add exactly that text at the end. If the user's or the project's instructions say to leave it out, or to use different text, they take precedence. If the session says nothing about it, add nothing.

Then show:

- the title and the description
- the commits that will be pushed
- the base branch, and whether the pull request opens as a draft
- any untracked files, as not part of the pull request

Wait for the user to say yes. A reply that asks for a change is not a yes: make the change and show again. With nobody to answer, stop here.

## 7. Push

Push the branch to the remote on the Git line, and set that as the branch's upstream. Never force, in any form.

If the push is refused, stop and show why. Do not pull, rebase or retry to get it through.

## 8. Open the pull request

Run `gh pr create` with:

- `--title` and the title
- `--body-file -`, with the description on standard input
- `--base` and the default branch
- `--head` and the current branch, which stops `gh` asking where to push
- `--draft`, if the arguments or the conventions page ask for a draft

## 9. Report

Give the link that `gh` printed. Do not merge.

## Done when

- The user said yes to what was shown, before anything was pushed
- The branch is on the remote, and was pushed without force
- One open pull request exists for the branch, and its link was reported
- A new description has the four parts, none longer than three bullets or sentences, and says nothing about what was missing before
- "How it was verified" states only what was run
- The title and the description hold no path on this machine and no reference to the notes folder
- Nothing was merged

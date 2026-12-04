---
name: cut-release
description: Prepare a release - check readiness, compile the change records, set the version, write the release notes and tag the commit locally. Run only when the user types it. It never pushes, publishes or deploys.
argument-hint: [major, minor or patch; add "dry run" to rehearse without changing anything]
disable-model-invocation: true
---

Prepare a release: $ARGUMENTS

Follow these steps in order. Stop at the first step that fails, and say why.

If the arguments say dry run, do steps 1 to 5 only. Preview everything, change nothing, and report what a real run would do.

## 1. Read the project profile and the release conventions

Open the project's `CLAUDE.md`. Read the **Verify**, **Docs** and **Release** lines in the **Project profile** section, and the release conventions page. The conventions give the version rule, the commands that compile the records and set the version, the tag format, and any criteria a first release must meet.

If the Release line is missing, say so and stop.

## 2. Check the preconditions

All must hold:

- the working tree is clean
- the current branch is the default branch, and it is up to date with its remote
- the verify command passes
- the docs check command passes

## 3. Gather the facts

- the last release tag, or that there is none
- the commit subjects since that tag
- the change records waiting in the records folder
- a preview of the compiled changelog for the new version, from the tool's preview mode
- the new version number, from the current version and the requested step

If the requested step is smaller than the conventions require for the records waiting, say so and stop.

## 4. Write the release notes

Use the `write-release-notes` skill for the new version.

## 5. Get it reviewed

Delegate to the `release-reviewer` subagent. Give it the facts from step 3, the verify and docs check results, and the path of the release notes. Show its report unchanged.

If its verdict is not **ready**, stop. In a dry run, stop here in any case and summarise.

## 6. Compile, set the version, commit

Run the command that compiles the change records into the changelog for the new version. Run the command that sets the version. Run the docs generate command, so generated pages carry the new version. Commit these changes with the message the conventions give.

## 7. Tag locally

Create the tag on that commit, in the format the conventions give.

## 8. Stop and hand over

Do not push. Do not publish. Tell the user:

- the version and the tag
- where the release notes are
- the exact commands that push the commit and the tag, and that publish the release
- how to undo this run before pushing: the commands that delete the local tag and reset the commit

## Done when

- A real run ends with one release commit and one local tag, and nothing pushed
- A dry run ends with nothing changed
- The reviewer's report was shown to the user
- The user has the exact commands to publish, and to undo

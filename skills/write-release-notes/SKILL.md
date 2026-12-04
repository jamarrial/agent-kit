---
name: write-release-notes
description: Write the release notes page for one version, for the people who use the software. Use during a release, after the change records for that version are final, and whenever asked to draft or revise release notes.
argument-hint: [the version]
---

Write the release notes for version: $ARGUMENTS

Follow these steps in order. Do not edit code or change records.

## 1. Read the project profile and the release conventions

Open the project's `CLAUDE.md` and find the **Release** line in the **Project profile** section. Read the conventions page it names: it says where release notes live and what sections they carry.

If the Release line is missing, say so and stop.

## 2. Gather the sources

- Every change record that belongs to this version. If the changelog for this version is already compiled, use that section.
- The documentation pages those records link to.
- The previous release notes, for form and tone.

The records are the only source of facts. If something you know about is not in a record, it does not go in the notes; say so in your report instead.

## 3. Write the page

Write it where the conventions say, with these parts, leaving out any that would be empty:

1. **One sentence** that says what this release is for.
2. **New**: what readers can now do. Lead with the most useful.
3. **Changed**: what behaves differently, and what readers will notice.
4. **Fixed**: problems that are gone.
5. **Action needed**: what a reader must do when upgrading, as numbered steps.
6. **Known limits**: what does not work yet and a reader might expect.

Rules:

- Every statement traces to a record.
- Group several records about one feature into one item.
- Leave out records of the internal type.
- Use the reader's words and the project's own terms.
- Link each item to its documentation page when there is one.
- Promise nothing about future versions.

## 4. Report

Give the path of the page, and list anything you left out and why.

## Done when

- The page exists where the conventions say
- Every statement on it traces to a change record for this version
- Nothing internal and nothing about the future is on it
- No code and no change record was edited

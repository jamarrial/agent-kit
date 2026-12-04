---
name: note-change
description: Write the change record for a finished change, one small file per effect a user, operator or integrator can notice. Use at the end of every change, after the docs are updated and before reporting the change as done.
argument-hint: [what changed, or leave empty to use the current diff]
---

Record this change for the next release: $ARGUMENTS

Follow these steps in order. Write only change records. Never edit the changelog itself; it is compiled from these records at release time.

## 1. Read the project profile and the release conventions

Open the project's `CLAUDE.md` and find the **Release** line in the **Project profile** section. You need the records folder and the conventions page. Read the conventions page: it gives the record types, the file naming and the check command.

If the Release line is missing, say so and stop.

## 2. Find what changed

List the files changed by this work: uncommitted changes, plus commits on this branch that are not on the default branch. Add anything named in the arguments.

## 3. Name the effects

From the changes, write down each effect someone outside the code could notice:

- a user: something they can now do, something that behaves differently, something that is gone
- an operator: a new setting, a changed default, a migration, a new prerequisite
- an integrator: a new, changed or removed route, field, tool or error

One effect is one record. Several commits that produce one effect are one record. A change with no outside effect gets one record of the internal type if the conventions have one, and otherwise none.

Check the records folder first. If a record for this effect already exists, update it.

## 4. Write each record

Name the file as the conventions say. Write one or two sentences:

- Say what the reader can now do, what changed for them, or what they must do.
- Use the present tense and the reader's words. No file names, no function names, no ticket history.
- If the reader must act when upgrading, start with what to do.
- If a documentation page covers it, link to that page.

## 5. Check

Run the record check command from the conventions, if there is one. Fix what it reports.

## 6. Report

List each record written, with its type and its one line.

## Done when

- Every outside effect of this change has exactly one record
- Each record is of a type the conventions define, and is named as they say
- The changelog itself was not edited
- No file outside the records folder was changed

---
name: take-stock
description: Establish what is actually built before planning or building. Use at the start of any session that will plan or build, when picking up work left by an earlier session or another person, and whenever the notes and the code may disagree.
argument-hint: [the area you are about to work on, or leave empty for the whole project]
---

Establish the current state of: $ARGUMENTS

Follow these steps in order. This skill looks and reports. It changes no code and fixes nothing.

## 1. Read the project profile

Open the project's `CLAUDE.md` and read the whole **Project profile** section. You need the verify command and the notes folder. If either is missing, say which and stop.

## 2. Read what was intended

In the notes folder, read `00-index.md`. Then read, for the area in question:

- the design note or build list that says what should exist
- the plan notes in `plans/`, newest first, and what each says it would build
- the titles in `decisions/`, and which decisions are marked superseded
- the newest note in `state/`, if there is one

## 3. Look at what exists

Look; do not assume. Record:

- the current branch, whether there are uncommitted changes, and the last commit's short hash and date
- the last twenty commit subjects
- the top-level folders and files
- the dependencies declared in each manifest
- the tasks or scripts the project defines
- for the area in question, the files that exist

## 4. Run the verify command

Run it and record the result: passed, or which checks failed and with what message. If it cannot run because a service is not started, say so and record that it was not run. Do not start long-running services unless the profile says how.

## 5. Compare

For each thing the notes say exists or was planned in this area, give exactly one status:

| Status | Meaning |
| --- | --- |
| Built and verified | It exists, and you ran it or a passing check covers it |
| Built, not verified | It exists, and nothing you ran proves it works |
| Partly built | Some of it exists. Say which parts |
| Not built | Nothing exists |
| Built differently | It exists, and differs from the notes. State the difference |

Then list anything that exists in this area and appears in no note.

## 6. Find leftovers

For each superseded decision and each abandoned plan that touches this area, look for what it left behind: files, folders, dependencies, configuration, tasks, lines in documentation. List each leftover with its path. Do not remove any of them.

## 7. Write the state note

Write `state/YYYY-MM-DD-short-area.md` in the notes folder:

1. **Snapshot**: date, branch, commit, uncommitted changes, verify result
2. **Status**: the table from step 5
3. **Unplanned**: what exists and is in no note
4. **Leftovers**: the list from step 6
5. **Open questions**: what you could not determine, and what would settle it

## 8. Report

Tell the user where the note is, and give the three facts that most affect the next piece of work.

## Done when

- A state note exists in the notes folder with all five parts
- Every status in it rests on something you looked at or ran in this session
- The verify result is recorded, or the note says it was not run and why
- No file outside the notes folder was changed

---
name: plan-change
description: Write a short plan before a multi-file change. Use before any change that touches more than one file, adds a dependency, or changes a schema or an API, and whenever the user asks for a plan.
argument-hint: [what you want to change]
---

Plan this change before writing any code: $ARGUMENTS

Follow these steps in order. Do not edit code at any point.

## 1. Read the project profile

Open the project's `CLAUDE.md` and find the **Project profile** section. You need three facts from it: the verify command, the layer order and the notes folder.

If the section or one of those facts is missing, say which one and stop. Do not guess it.

## 2. Read the notes

In the notes folder, read `00-index.md` and `intent.md`. Read the titles in `decisions/`, and open any decision that touches the area you are changing. Check `plans/` for an earlier plan on the same area.

If the notes folder is not reachable in this session, say so and stop.

## 3. State the goal

Write the goal as one sentence. If the request conflicts with `intent.md` or with an accepted decision, say so now, name the conflict, and ask how to proceed.

## 4. List the assumptions

List every assumption the plan rests on. Mark each one:

- **verified**: name the file and line, or the documentation page, that confirms it
- **unverified**: you believe it but have not checked
- **asked**: you are asking the user

An assumption about what the user wants is never "verified" unless the user or `intent.md` says it.

## 5. Ask, at most three questions

Ask only questions whose answer would change the plan. Wait for the answers before going on. If nothing would change the plan, ask nothing.

## 6. Write the plan note

Write it to `plans/YYYY-MM-DD-short-title.md` in the notes folder, with these five parts:

1. **Goal**: the one sentence
2. **Out of scope**: what this change deliberately leaves alone
3. **Assumptions**: the marked list
4. **Steps**: numbered, each naming the files it touches
5. **Verification**: the verify command from the project profile, plus anything specific to this change

## 7. Get it reviewed

Delegate to the `agent-kit:scope-guard` subagent. Give it the path to the plan note. Append its findings to the note under a **Review** heading, unchanged.

## 8. Stop

Tell the user where the plan note is, summarise it in three lines, and report the reviewer's verdict. Wait for approval before any code changes.

## Done when

- The plan note exists in the notes folder with all five parts
- Every assumption carries one of the three marks
- The reviewer's findings are in the note
- No file outside the notes folder was changed

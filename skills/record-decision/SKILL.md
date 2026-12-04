---
name: record-decision
description: Record a settled choice between real alternatives as a numbered decision note. Use when the user picks one option over another, when an assumption in a plan is replaced by a decision, or when an earlier decision is reversed.
argument-hint: [the choice that was made]
---

Record this decision: $ARGUMENTS

Follow these steps in order. Do not edit code at any point.

## 1. Read the project profile

Open the project's `CLAUDE.md` and find the notes folder in the **Project profile** section.

If the section or the notes folder is missing, say which and stop. If the notes folder is not reachable in this session, say so and stop.

## 2. Check that it is a decision

A decision has all three of these:

- at least two alternatives that were really considered
- one of them chosen
- the choice made by the user, or stated in the user's own notes

If the user has not chosen yet, set out the alternatives and ask. Never record your own preference as a decision. If this is a fact, a task or a plan step, say so and stop: it belongs somewhere else.

## 3. Read the existing decisions

In the notes folder, read the index in `decisions/` and the titles of the notes there. Find:

- the highest number in use
- any earlier note on the same subject

If an earlier note already says the same thing, say which one and stop. If an earlier note says something different, the new note supersedes it.

## 4. Write the note

Write one new file in `decisions/`, named with the next number and a short title, in the same pattern as the files already there.

Copy the format of the newest note in the folder: the same front matter keys and the same headings. If the folder has no notes yet, use this format:

```markdown
---
type: decision
number: 1
date: "YYYY-MM-DD"
status: accepted
---
# 0001: The decision, as one plain sentence

## Context

What forced a choice, and the alternatives that were considered.

## Decision

What was chosen.

## Why

The reasons the user gave. If you add a reason of your own, mark it as yours.

## Consequences

What this makes easier, what it makes harder, and what would cause it to be revisited.
```

Keep it short. Use the user's reasons, in the user's words where you have them.

## 5. Mark the note it supersedes

Only if step 3 found one. In the earlier note, change the status line in the front matter to say which note supersedes it, in the form the folder already uses. Change nothing else in that note. An accepted note's text is never edited.

## 6. Update the index

If `decisions/` has an index, add one row for the new note in the same form as the rows already there. If a note was superseded, mark its row the way earlier superseded rows are marked.

## 7. Report

Tell the user the path of the new note, its title, and which note it supersedes, if any.

## Done when

- One new numbered note exists in `decisions/`, with the next number in sequence
- It names the alternatives, the choice and the user's reasons
- A superseded note has its status changed, and nothing else
- The index, if there is one, lists the new note
- No file outside the notes folder was changed

---
name: write-doc
description: Write one new documentation page for one reader. Use when a feature, command, screen or concept has no page yet, when sync-docs reports a gap, or when asked to document something.
argument-hint: [what to document, and for whom]
---

Write a documentation page for: $ARGUMENTS

Follow these steps in order. Do not edit code at any point.

## 1. Read the project profile and the conventions

Open the project's `CLAUDE.md` and find the **Docs** line in the **Project profile** section. Then read the conventions page it names.

If the Docs line is missing, say so and stop.

## 2. Name the reader and the question

Write one line: who reads this page, and the one question it answers for them. The reader is either someone using the product or someone changing it. Never both.

If the page would answer two questions or serve two readers, it is two pages. Say so and ask which to write first.

## 3. Check that it is not already written

Search the docs folder for the subject. If a page already covers it, stop and name the `sync-docs` skill.

## 4. Choose the kind of page

| Kind | Answers | Shape |
| --- | --- | --- |
| How-to | How do I do this? | Numbered steps to one goal |
| Concept | What is this, and why does it behave this way? | Short explanation, a table of terms if needed |
| Troubleshooting entry | Why did this fail? | What you see, the cause, the fix. Add it to the existing troubleshooting page |
| Reference | What are all the values? | Do not write it by hand |

Reference material that can be read from the code is generated, not written. Say which source it should come from, propose adding it to the project's generator, and stop.

## 5. Gather the facts from the source

Read the code that implements the subject. Take every command, flag, setting, file name, default and message from that code. Design notes can explain intent, but a statement about what the software does comes from the software.

If the subject is not built yet:

- A how-to cannot be written. Say so and stop.
- A concept page may describe the design, with the note the conventions give for planned features at its top.

If the conventions name a workflow registry and a readiness list, and this page documents a workflow:

- find the workflow's entry in the registry, or add one
- check every item on the readiness list against the code and against a run of the workflow
- if an item is not met, stop and list what is missing. A workflow page is not published half-ready

## 6. Write the page

- The title is the reader's goal, in their words.
- The first sentence is the answer, or what the reader will have at the end.
- Each step is one action, with the exact command and what the reader should then see.
- Use the present tense for what works. No "will", "soon" or "planned" outside a planned-feature note.
- Use the project's own terms. If the notes folder has a glossary, use its words and no synonyms.
- Leave out history and design reasoning.
- Add the front matter the conventions require.

## 7. Place it

Put the file in the folder the conventions give for this reader. If the conventions keep navigation in this repo, add the page to it. Link to it from its section's index page. If the page documents a registered workflow, set its page and status in the registry.

## 8. Check

Run the check command from the profile. Fix every failure.

## 9. Report

Give the path of the new page, its reader and its question, and anything you could not confirm from the code.

## Done when

- One new page exists, for one reader, answering one question
- Every command, setting and file name on it was read from the code
- It is linked from its section index, and its registry entry is updated if it has one
- The check command passes
- No code was changed

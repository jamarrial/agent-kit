---
name: check-library
description: Check a library's current documentation before writing or changing code that calls it. Use before using any third-party library function, class, command-line flag or configuration key, when adding or upgrading a dependency, and when asked to verify existing code against current docs.
argument-hint: [library, and what you want to do with it]
---

Check current documentation for: $ARGUMENTS

Do this before writing the code that depends on it. Do not edit any file at any point. This skill only checks and reports.

## 1. Name what is being checked

List, in plain words:

- the library
- each function, class, command, flag or configuration key you intend to use, or that the code under review already uses
- the version in use: read it from the project's lock file, or from its dependency manifest if there is no lock file. If the library is not installed yet, say "not installed" and check the latest release

If you cannot name a specific call, flag or key, you are not ready to check. Say what you still need to decide and stop.

## 2. Read the project's reference card, if there is one

Open the project's `CLAUDE.md` and find the notes folder in the **Project profile** section. In that folder, look in `reference/` for a card on this library. Read it for two things: how this project already uses the library, and the Context7 library ids listed at its end.

A card is a starting point, not proof. Note its `verified` date.

If there is no profile, no notes folder or no card, say so in one line and continue. This step is optional.

## 3. Query the current documentation

Use the Context7 tools: `resolve-library-id` first, unless the reference card already gave the id, then `query-docs`.

- Ask one question per call, about one call, flag or key
- Pass the version from step 1 when the tool accepts one
- Make at most three calls per library. If three are not enough, report what is still unchecked

If the Context7 tools are not available in this session, say so plainly. Then read the library's official documentation site instead. If you can reach neither, do not fall back on memory: mark every item **not checked** and stop.

## 4. Mark each item

Give each item from step 1 exactly one mark:

- **confirmed**: current docs show it as you intend to use it. Name the page or source
- **changed**: it exists, but the name, arguments, default or behaviour differs from what you intended or from what the code does. State the current form
- **not found**: current docs do not show it
- **not checked**: you could not reach documentation for it

Something you remember but did not find in the documentation is **not found**, never **confirmed**.

## 5. Report

Give the result as a short table: item, mark, source, and for **changed** the current form. State the version you checked against.

Then say one of three things:

- all items are confirmed, and the code can be written as planned
- some items are changed, and here is what the code must use instead
- some items are not found or not checked, and the user should decide how to proceed

If the reference card disagrees with current docs, name the stale line. Do not edit the card.

## Done when

- Every item from step 1 carries exactly one of the four marks
- Every **confirmed** and **changed** item names its source
- The version checked against is stated
- No file was changed

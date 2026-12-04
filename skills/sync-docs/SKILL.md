---
name: sync-docs
description: Bring the project's documentation up to date with a code change. Use at the end of any change that alters a command, a setting, an endpoint, a screen, a file layout or visible behaviour, before reporting the change as done, and whenever asked to update the docs.
argument-hint: [what changed, or leave empty to use the current diff]
---

Update the documentation for this change: $ARGUMENTS

Follow these steps in order. Edit only documentation files. If the code is wrong, report it; do not change it here.

## 1. Read the project profile

Open the project's `CLAUDE.md` and find the **Docs** line in the **Project profile** section. You need: the docs folder, the check command, the generate command, the stale command and the conventions page.

If the Docs line is missing, say so and stop. If one of the commands is given as `none`, skip the step that uses it and say that you skipped it.

## 2. Read the conventions

Read the conventions page the profile names. It says how pages are organized, what front matter a page carries, which pages are generated, and where the project states what works.

## 3. Find what changed

List the files changed by this work: uncommitted changes, plus commits on this branch that are not on the default branch. Add anything named in the arguments.

From that list, write down each thing a reader could notice: a command, a flag, a setting, an endpoint, a screen, a file or folder name, a default, a message, a behaviour.

If nothing a reader could notice changed, say so, run step 8, and stop.

## 4. Regenerate

Run the generate command. Generated pages are never edited by hand. If a generated page is wrong, the source or the generator is wrong: report that instead.

## 5. Find the affected pages

Build one list of page and reason, from two sources:

- the stale command's output
- a search of the docs folder for the name of each thing from step 3

## 6. Update each affected page

For each page, read the page and read the changed source. Then do one of two things:

- **Leave it.** The page is still true. Note why in one line.
- **Edit it.** Change only the statements this change made wrong or incomplete. Keep the page's structure and voice. Do not rewrite a page that needed one sentence.

Rules for every edit:

- Take each command, file name, setting and value from the source in front of you, never from memory.
- Describe only what works now. Do not describe a planned feature as working.
- State a fact once. If another page already owns it, link to that page.
- Leave design reasoning out. It belongs in the project's notes.

If the change added something a reader needs and no page covers it, do not write a new page here. List it as a gap and name the `write-doc` skill.

## 7. Settle draft notes and status

- A page that carries a draft note keeps it until you have confirmed every command, file name and setting on that page against the code. When all are confirmed, remove the note. Otherwise leave it and list what is unconfirmed.
- If the conventions name a place that states what works, or a workflow registry, update the entries this change affects. Mark something as working or built only if the project's verify command passes.

## 8. Check

Run the check command. Fix every failure that the docs cause. If a failure shows that the code is wrong, report it and stop.

## 9. Report

- Pages edited, one line each on what changed
- Pages checked and left alone
- Gaps that need a new page
- Draft notes removed, and draft notes remaining with what is unconfirmed
- Whether the project keeps change records. If its profile has a Release line, name the `note-change` skill as the next step

## Done when

- The generate command has run and the check command passes
- Every page on the stale list was either edited or deliberately left, with a reason
- No page describes a planned feature as working
- No file outside the docs folder was changed, apart from generated output

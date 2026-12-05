---
name: commit-change
description: Stage and commit one finished change, file by file, with a message that follows the seven rules of a good commit message. Use when the user asks to commit, in any words, and when a plan the user approved has a commit step. Never start it only because a change looks finished.
argument-hint: [what to commit, or leave empty to use the change just made; add any issue numbers]
---

Commit this change: $ARGUMENTS

Follow these steps in order. Stop at the first step that fails, and say why. This skill makes one commit. It does not push.

## 1. Check that a commit was asked for

One of these must hold:

- the user typed this skill
- the user asked for a commit in this conversation
- a plan the user approved has a commit step, and this is that step

If none holds, say so and stop. Stage nothing.

## 2. Read the project profile

Open the project's `CLAUDE.md`, which is at the project's root or in its `.claude` folder, and read the **Verify**, **Notes folder** and **Git** lines in the **Project profile** section. The Git line gives the default branch, the remote, whether direct commits to the default branch are allowed, the paths never to stage, and the conventions page. If the conventions page is not `none`, read it.

If one of the three lines is missing, say which and stop.

Read the rest of `CLAUDE.md` for any file or folder it says not to read or not to commit.

## 3. Look at what changed

Record three separate lists:

- files already staged
- tracked files that are modified and not staged
- untracked files

Record the current branch, and whether the last commit is on the remote.

## 4. Check the branch

If the current branch is the default branch and the Git line says direct commits are not allowed, stop. Say that the Git line is the reason, and propose a branch name. Create the branch only if the user says yes.

## 5. Name the one change

One commit holds one logical change: something a reader of the history could describe in one subject line and undo by itself.

Take the change from the arguments, from the user's request, or from the plan step. Sort every file in the three lists into "part of this change" or "not part of it".

Stop and propose a split, one line per commit with its files, in three cases:

- the files already staged hold two concerns
- one file holds two concerns. This skill stages whole files
- nothing says which change is meant, and the changes hold more than one

Modified and untracked files that are not part of the change are no reason to stop. Leave them as they are and name them in the report.

## 6. List the files to stage

Write the list, one path per line. Then take off it, and name with the reason:

- any file `CLAUDE.md` says not to read or not to commit
- any path on the Git line's "Never stage" list
- any secrets file: an environment file, a private key or certificate, a credentials or token file, a password store
- any local-settings file: one that holds one person's or one machine's choices, such as a file with `local` in its name beside a shared one, or an editor's per-user folder

A file is refused for what it is. It is refused whether or not the project ignores it, and whether or not it was asked for.

If a refused file is already staged, stop and say which. Do not unstage it yourself.

Show the list.

## 7. Run the verify command

Run it. If it fails, stop and show what failed. Stage nothing.

## 8. Stage the files

Stage each file on the list by its own path. Never use a catch-all: no flag that stages everything, no directory, no wildcard, and no commit flag that stages for you.

Then compare what is staged with the list. If anything else is staged, stop.

## 9. Write the message

Follow the seven rules from Chris Beams, "How to Write a Git Commit Message", https://cbea.ms/git-commit/. Here they are in this kit's words:

1. **Put one empty line between the subject and the body.** Git and its tools treat the first line as the title of the commit.
2. **Keep the subject short.** Aim for 50 characters. Never go over 72. A subject that will not fit usually means the commit holds two changes: go back to step 5.
3. **Start the subject with a capital letter.**
4. **Do not end the subject with a full stop.**
5. **Write the subject as a command.** It must complete the sentence "If applied, this commit will ...". "Add the export route" does. "Added the export route" and "Export route changes" do not.
6. **Wrap the body at 72 characters.** Git does not wrap it for you.
7. **Use the body to say what changed and why.** Leave out how. The diff shows how.

Three more rules:

- Write a body only when the why is not obvious from the subject. A commit that needs no explanation has a subject and nothing else.
- Put issue references at the bottom, after an empty line, in the form the conventions page gives. With no conventions page, write one line per issue: `Resolves: #123` for an issue this commit closes, `See also: #456` for one it relates to. Reference only issues that the arguments, the user or the plan named.
- If the conventions page gives a form for the subject, follow it within the limits above.

## 10. Leave attribution to the session

This skill has no rule of its own about attribution or co-author lines. Do what the session says:

- If Claude Code's instructions for this session give a line to end commit messages with, add exactly that line, in the last block of the message, after the issue references.
- If the user's or the project's instructions say to leave such a line out, or to use a different one, they take precedence.
- If the session says nothing about it, add nothing.

Never invent such a line, and never drop one the session calls for.

## 11. Check the message as public text

A commit message is public. It must not contain:

- a path on this machine: a home folder, a user name inside a path, a temporary folder
- a reference to the notes folder: its name used as a place, a path into it, or the file name of a note
- text copied from a note

Where the notes folder has the same name as the project, the name may appear when it means the project.

Rewrite the message in the project's own terms until it passes.

## 12. Commit

Show the message. Then commit without waiting, passing the message so that its line breaks are kept.

Always make a new commit. Amend only when the user asks for it and the commit to amend is on no remote. Never amend a commit that has been pushed.

If the commit fails, stop and show the output.

## 13. Report

- the commit's short id and its subject
- the files in it
- what is still modified or untracked, and any file that was refused

## Done when

- One new commit exists, and it holds exactly the files that were listed
- The subject is 72 characters or fewer, starts with a capital letter, has no full stop at the end, and completes "If applied, this commit will ..."
- The verify command passed before anything was staged
- No refused file is in the commit, and nothing was staged with a catch-all
- The message holds no path on this machine and no reference to the notes folder
- Nothing was pushed, and no pushed commit was amended

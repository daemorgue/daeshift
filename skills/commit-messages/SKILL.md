---
name: commit-messages
description: How to write a commit message and a pull request's title and description so a person can read them, in git log and on GitHub. Covers the subject format, the subject rules, the reader-first body, plain text and what never goes in. Use when writing a commit, opening or editing a pull request, or reviewing either.
---

# Commit messages

Pull requests are squash merged, and the squash commit takes the pull
request's title as its subject and its description as its body. So a
pull request is written as the commit it becomes, and a person reads
it twice: on GitHub before the merge, and in `git log` after. Read
`references/sources.md` only when asked why a rule exists.

## Subject

- The subject has the form `[TASK-<id>] <part>: <summary>`, as in
  `[TASK-19] Hooks: Check one subject format`. Board work outside a
  task, only in the project repository, uses `[Board] <part>: <summary>`, as
  in `[Board] Tasks: Add TASK-29`. The commit hook rejects any other
  form.
- The part names what changes, in a word or two a new engineer knows:
  `Installer`, `Hooks`, `Skills`. It has no colon.
- The summary is in the imperative and finishes the sentence "If
  applied, this commit will …": "Add", "Fix", "Check", not "Added" or
  "Fixes".
- The summary starts with a capital letter and has no period at the
  end. The whole subject is about 50 characters; 72 at most.
- One blank line separates the subject from the body.

## Body

Plain text, wrapped at 72 characters, in this order. Leave out a part
that has nothing to say, except the first.

1. **What changes for the reader.** One short paragraph: what someone
   using the repo notices after this commit. Start with the effect,
   not with the code.
2. **Why.** What was wrong or missing before, in a sentence or two.
3. **How to see it.** A command to run or a place to look, so the
   reader can check it works.
4. **Risk.** What could break, and for whom. Leave out only when
   nothing could.
5. **Changes.** A list, one item per change, each starting with `- `
   and a verb: `- Add …`, `- Check …`.

Parts 2 to 5 start with "Why:", "To see it:", "Risk:" and "Changes:",
so a reader can skip to the one they need. The template is
`references/templates/commit-message.txt`.

## Write for a person

- Write for an engineer who is new to the part: plain words, every
  term either common or explained the first time.
- In a message, show a format by a real example, never by a
  placeholder in angle brackets: GitHub hides `<anything>` as an HTML
  tag, so "[TASK-<id>]" shows as "[TASK-]".
- No headings, bold, code spans or links in Markdown: they show up as
  literal symbols in `git log`. Put a command on its own line,
  indented by four spaces, and quote a short value in double quotes.
- Say what changed and why, not how. The diff shows how.

## Never in a message

- Acceptance criteria, criterion numbers, review passes, "PR 1" or
  "PR 2": they live in the task.
- Agent or tool jargon a person would not use, such as "session",
  "chapter" or a skill's name.
- Credit to an AI tool, as a `Co-Authored-By` trailer or a "Generated
  with" line. The no-AI-attribution hook rejects it.

## Pull requests

- The title is the subject and the description is the body, written
  by these rules. Nothing else is posted for the reader: there is no
  separate review comment, and review findings stay in the task's
  notes.

## Commits on a branch

Every commit on a task branch has a subject in the format, since the
hook checks each one. Its body may be short: the squash commit keeps
only the pull request's title and description.

## Gotchas

- A description that opens with history ("The hook used to …") makes
  the reader dig for what changed. Put the effect first, then why.
- Check a new description where people read it: `gh pr view --web`,
  or render it with `gh api markdown`, and look for anything that
  vanished.

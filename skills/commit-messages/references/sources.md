# Sources for commit-messages

Checked on their pages on 2026-12-05.

- The rules come from bedford's Commit Messages guide
  (daemorgue/bedford, governance/version-control/commit-messages.md,
  working draft, GPL-3.0, the same licence as daeshift). It follows
  Chris Beams' [How to Write a Git Commit
  Message](https://cbea.ms/git-commit/): a blank line after the
  subject, a subject of about 50 characters that starts with a capital
  letter, has no period and is in the imperative, a body wrapped at 72
  characters that says what and why rather than how. bedford adds: no
  headings, bold or code spans, no acceptance criteria, no AI credit,
  and pull requests written as the squash commit they become.
- Changed from bedford, by decisions on the daemorgue board:
  - The subject format `[TASK-<id>] <part>: <summary>` and
    `[Board] <part>: <summary>` is decision-20, checked by daeshift's
    commit-prefix hook.
  - The body's order (what changes for the reader, why, how to see it,
    risk, then the list of changes) is decision-19 as amended on
    2026-12-05. bedford opened with why, then the list; a description
    in that order read as history and left out what changed for the
    reader.
  - Showing formats by real examples, never by angle-bracket
    placeholders, is the same amendment: GitHub's Markdown renderer
    drops them as HTML tags, which emptied every format in daeshift's
    pull request 57.
  - Plain words for an engineer new to the part, and no task-internal
    labels or agent jargon, are decision-19.
- The template's example is daeshift's pull request 57, as rewritten
  under that amendment.

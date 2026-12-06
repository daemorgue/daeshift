---
name: readme-writing
description: How to write a code repository's README.md as a short, approachable quickstart that says what the project is and gets a reader running, with everything else linked elsewhere. Covers the template, the opener, badges, install, usage, links, the length limits and what moves out. Use when writing, rewriting or reviewing a code repo's README, alongside style-user-documentation.
---

# Writing a README

A README is the front door. Most visitors scan it for a minute and
decide whether to try the project, so it does two things only: say what
the project is, and get the reader running. In Diátaxis terms it is a
how-to guide, opened by a short orientation. Approachable and concise
come before complete. Everything else lives in the repo's `docs/`
folder or in `--help`, and the README links there. Reference has one
copy, in the project repo's wiki; the README never repeats it. The
template is `references/templates/README.md`. Read `references/sources.md` only
when asked why. If style-user-documentation is not installed yet, say
so and follow this skill alone.

## The shape

In this order, with these headings:

1. **Title:** the project's name as a `#` heading.
2. **Badges:** at most one row, status only: CI, coverage, license,
   release version. Nothing decorative.
3. **What is this?** One short paragraph, about 50 words: what the
   project is and why someone would use it. Add a second short
   paragraph, two or three lines, only for something the reader must
   know before installing, such as a risk.
4. **How to install:** the basic case only, as one block of commands
   the reader can copy, introduced by one line such as "Open a
   terminal and run the following:". Write commands without a prompt
   sign such as `$`, so they paste as they are. Link to a guide in
   `docs/how-to/` for other platforms, caveats and installing from
   source.
5. **Usage:** one to three real examples of the commands or code a
   reader runs first, each with a line saying what it does. Then one
   line saying where the full options are, such as "Run `tool --help`
   for every option."
6. **Links:** a short list: the documentation (the repo's `docs/`, or
   the website it is published to), the source, and where to report a
   problem.

No License section: GitHub shows the `LICENSE` file beside the README,
and the badge row may carry it.

## Limits

- The first command a reader can copy comes within the first 20 lines.
  This limit wins over the opener: shorten What is this? to keep it.
- The whole README is about 100 lines. More than 120 needs the
  developer's approval.
- No tables of options, configuration keys, rules or exit statuses.
- No build, release or version internals.
- Examples, never syntax summaries such as `tool [OPTIONS] [PATHS...]`.

## What goes elsewhere

| Content | Where it goes |
|---|---|
| Every option, flag, configuration key, exit status and output format | `--help`; the reference itself stays in the project wiki, which the README never links to |
| Writing a configuration, with examples | `docs/how-to/` |
| Features in depth, design, history, internals | `docs/explanation/` |
| Other platforms, installing from source, upgrades | `docs/how-to/` |
| Learning the tool step by step | `docs/tutorials/` |
| Writing plugins or custom rules, contributing | `docs/how-to/` or `CONTRIBUTING.md` |

When rewriting a README, move each passage to its place before cutting
it, and check that every link in the README opens. If the page a
passage belongs on does not exist yet, write that page first, or keep
the passage out of the README until it does. A README never links to
a page that is not there.

## Gotchas

- A Features section grows into reference. Say the one thing the
  project does best in What is this?, and show the rest in Usage.
- Writing for the maintainer instead of the visitor: version numbering,
  test commands and repository layout are for contributors.
- A link to a file the reader cannot open, such as one ignored by git
  or not yet pushed, is worse than no link.

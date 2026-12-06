# Sources for readme-writing

The research is doc-4 on the daemorgue board (2026-12-05): all 71
READMEs in github.com/mjwhitta's own repositories, the sources below,
and tired-labs/tiredize's README as the counterexample.

## The shape

- mjwhitta's READMEs, the model the developer chose: 29 of 71 use
  exactly the headings "What is this?", "How to install", "Usage" and
  "Links" in that order, and 40 to 44 have each of them. Of the 67 with
  10 lines or more, the median is 63 lines, with its first code block
  at line 15. 33 open the install section with "Open a terminal and run
  the following:". 13 point to `-h` or `--help` for the full options.
  None has a License section; 32 show a license badge and 24 a CI
  badge.
- [GitHub Docs, About
  READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes):
  a README says what the project does, why it is useful, how to get
  started, where to get help and who maintains it; "Longer
  documentation is best suited for wikis."
- [Google's README
  guide](https://google.github.io/styleguide/docguide/READMEs.html):
  "At a minimum, your README.md file should contain a link to your
  user- and/or team-facing documentation", with "copyable" commands.
- [Write the Docs, A beginner's guide to writing
  documentation](https://www.writethedocs.org/guide/writing/beginners-guide-to-docs/):
  "Keep your install instructions to a couple of lines for the basic
  case. Link to a page with more information and any caveats";
  "Provide a small code example".
- [Standard Readme](https://github.com/RichardLitt/standard-readme):
  install and usage each need a code block; the short description
  stays under 120 characters.

## The opener

The "about 50 words" comes from mjwhitta's 40 "What is this?"
sections, counted without their bullet lists: median 23 words in two
sentences, three quarters under 47
words. The longest, mspac at 146 words, adds a warning the reader needs
before installing, hence the one allowed second paragraph.

## The kind of page

[Diátaxis](https://diataxis.fr/how-to-guides/): a how-to guide is
"goal-oriented", and "In how-to guides, practical usability is more
helpful than completeness". Reference should "describe and only
describe", so option tables and contracts go to reference pages.

## The limits

- [Nielsen Norman Group, How users read on the
  web](https://www.nngroup.com/articles/how-users-read-on-the-web/):
  "79 percent of our test users always scanned any new page they came
  across".
- The 20-line and 100-line limits follow mjwhitta's medians (line 15,
  63 lines) with room to spare; 120 lines is the point where the
  developer decides.
- [Make a README](https://www.makeareadme.com/) argues "too long is
  better than too short". The developer chose the other way
  (2026-12-05): approachable and concise above all, with the detail
  moved to other documentation, which Make a README also suggests.

## The counterexample

tired-labs/tiredize's README (2026-12-05): 539 lines, the first
copyable command at line 60, 257 lines of configuration reference, and
five links that returned 404 on GitHub.

# Contributing to daeshift

Thanks for taking an interest in daeshift. It's a small project, built
mostly for one person's way of working with coding agents, and it's
still early. Bug reports, questions and ideas are all welcome. If you
want to change something bigger, open an issue first so we can talk it
over before you spend time on it.

A lot of daeshift's code is written by coding agents and reviewed by
the maintainer before it's merged. The rules below apply to everyone,
person or agent.

## Reporting a problem or suggesting a change

Open an [issue](https://github.com/daemorgue/daeshift/issues/new/choose)
and pick the bug report or feature request form. For a bug, the most
useful things are the exact command you ran, what it printed, and the
release you're on, which `git -C ~/.daeshift describe --tags` tells you.

## Setting up to work on daeshift

daeshift is written in bash and tested with bats. To get the pinned
versions of bats, ShellCheck and yq that CI uses, run this from a
clone:

```
ci/install-tools /tmp/daeshift-tools
export PATH="/tmp/daeshift-tools/bin:${PATH}"
```

Then run the tests and the checks CI runs:

```
bats tests
shellcheck bin/daeshift ci/check-* ci/install-tools libexec/* \
  git/hooks/checks/* git/hooks/pre-commit runners/pi/launch tests/*.bats
ci/check-root
ci/check-skills
```

The git hook tests need pre-commit and skip themselves without it. To
run them too, install it from `requirements/pre-commit.txt` into a
virtual environment and point `DAESHIFT_TEST_PRE_COMMIT` at its
`pre-commit` command. CI never skips them.

## Naming a branch

Branch names follow [Conventional Branch](https://conventional-branch.github.io/):
a type, a slash, and a few lowercase words joined by hyphens.

```
feat/project-pull-progress
fix/long-repos-list
chore/update-pinned-tools
```

Use `feat/` for something new, `fix/` for a bug, and `chore/` for
everything else, such as documentation or dependency updates. The
maintainer plans work as tasks on a private board, and work done for
one of those tasks puts its ID right after the slash, as in
`fix/task-31-long-repos-list`. If you're contributing from outside,
just leave the task ID out.

## Writing commit messages

Commit titles follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
The title names the type of change, the part of daeshift it touches,
and what the commit does, written as an instruction:

```
fix(installer): accept a listed repo in a long repos.yaml
```

The commit types are a longer list than the branch types: `feat`, `fix`,
`docs`, `test`, `refactor`, `ci`, `build` and `chore`. Keep the title to
about 50 characters, start the summary in lowercase, and leave off the
final period.

After a blank line, the body explains why the change was needed and
what it does, in plain sentences wrapped at 72 characters. Someone
reading `git log` in a year should understand it without the pull
request. At the end, add `Closes #12` if the commit fixes an issue,
and `Task: TASK-31` if it belongs to one of the maintainer's tasks.
Please don't add lines crediting an AI tool. In a clone that daeshift
manages, its git hooks check these rules when you commit.

## Opening a pull request

Fill in the pull request template. It asks what the change does and
why, and how you tested it, which is the one section you can't skip.
There's also room for notes to the reviewer, such as anything you're
unsure about. Write it for someone who hasn't followed your work. It's
read on GitHub, so use ordinary Markdown and don't wrap lines by hand.

Keep each pull request to one change, and to about 400 changed lines or
fewer, so it can be reviewed properly. CI has to pass on Linux and
macOS. The maintainer reviews every pull request and merges it as one
commit, whose description lists the commit messages from your branch,
so write those for the history.

## License

By contributing, you agree that your work is licensed under the
project's [GPL-3.0 license](LICENSE).

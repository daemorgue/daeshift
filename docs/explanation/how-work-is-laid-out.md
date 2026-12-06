# How work is laid out

## Projects and code repos

Each project is a git repo of its own, the project repo. It holds the
project's board, its notes for agents, and its architecture maps, and
it lists its code repos. The code repos are cloned inside it:

```
~/.daeshift/local/projects/
  <project>/                  the project repo
    backlog/                  the Backlog.md board
    wiki/                     reference for agents
    maps/<repo>/              each code repo's groma map
    .config/repos.yaml        the project's code repos
    repositories/<repo>/      each code repo, cloned here
```

Code repos hold the code and the documentation people read. Agent
instructions come from daeshift and from the project repo, never from
a file committed to a code repo.

daeshift builds on four tools: [pi] runs the agent sessions,
[Backlog.md] tracks the work as Markdown tasks, [groma.md] keeps a C4
map of each code repo's architecture, and [pre-commit] runs each
repo's commit checks from a per-repo config kept in its project repo.

## What is in this repo

```
instructions.md   instructions every session receives
skills/           knowledge an agent loads when a task needs it
prompts/          reusable prompts, run as /commands
runners/
  pi/             the parts only pi understands
    extensions/   code that adds commands and checks to pi
    agents/       roles, read by the subagent extension
services/         templates for the board and map services
  systemd/        as systemd user units, for Linux
  launchd/        as user LaunchAgents, for macOS
templates/project/
                  the files a new project starts from
docs/             this documentation
ci/check-root     the check that keeps the root free of instruction files
tests/            tests for daeshift's scripts
```

The top-level parts work with any agent tool: skills follow the open
[Agent Skills] format, and instructions and prompts are plain
Markdown. Anything only one tool understands lives in
`runners/<tool>/`, so trying another tool means adding a folder there.

## Nothing at the root that tools search for

Projects are kept inside daeshift's folder, and agent tools read
instruction files such as `AGENTS.md` from every folder above the one
they start in. A file like that at daeshift's root would reach every
session in every project. So the root never holds `AGENTS.md`,
`CLAUDE.md`, or a Backlog.md board or its config. CI runs
`ci/check-root` to enforce this.

[Agent Skills]: https://agentskills.io/specification
[Backlog.md]: https://github.com/MrLesk/Backlog.md
[groma.md]: https://github.com/MrLesk/groma.md
[pi]: https://pi.dev
[pre-commit]: https://pre-commit.com/

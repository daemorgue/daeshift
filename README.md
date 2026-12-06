# daeshift

[![CI](https://github.com/daemorgue/daeshift/actions/workflows/ci.yaml/badge.svg)](https://github.com/daemorgue/daeshift/actions/workflows/ci.yaml)
[![License](https://img.shields.io/github/license/daemorgue/daeshift)](LICENSE)

## What is this?

daeshift sets up a machine for agent-assisted development. It keeps
each project's board, notes, and maps in a project repo. It starts [pi]
agent sessions with the same instructions, skills, and commit checks
everywhere. It is in early development.

## How to install

Install the [prerequisites](requirements/prerequisites) with your
package manager, then open a terminal and run the following:

```
git clone https://github.com/daemorgue/daeshift.git ~/.daeshift
~/.daeshift/bin/daeshift --install
```

The installer asks before it changes anything. Add the `PATH` line it
prints to your shell profile. The [install guide](docs/how-to/install.md)
has every step.

## Usage

Add a project, which clones its project repo and code repos. No
project yet? [Create one](docs/how-to/create-a-project.md) first.

```
daeshift --add-project git@github.com:you/project-context.git --name project
```

Start an agent session in it:

```
daeshift --project project
```

Bring the project and its code repos up to date:

```
daeshift --project project --pull
```

Run `daeshift --help` for every option.

## Links

- [Documentation](docs/)
- [Source](https://github.com/daemorgue/daeshift)
- [Report a problem](https://github.com/daemorgue/daeshift/issues)

[pi]: https://pi.dev

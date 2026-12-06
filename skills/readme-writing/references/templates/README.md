# toolname

[![CI](https://github.com/OWNER/toolname/actions/workflows/ci.yaml/badge.svg)](https://github.com/OWNER/toolname/actions/workflows/ci.yaml)
[![Coverage](https://img.shields.io/coverallsCoverage/github/OWNER/toolname)](https://coveralls.io/github/OWNER/toolname)
[![License](https://img.shields.io/github/license/OWNER/toolname)](LICENSE)

## What is this?

toolname checks your Markdown files against rules you write in YAML, so
every document in a project has the same sections and style. Run it by
hand, in a pre-commit hook or in CI.

## How to install

Open a terminal and run the following:

```
$ pip install toolname
$ toolname --version
```

Other platforms and installing from source: see the
[install guide](https://github.com/OWNER/project/wiki/install).

## Usage

Check one document against a schema:

```
$ toolname --markdown-schema schema.yaml README.md
README.md:12:1: [schema.section] missing section "Usage"
```

Check every document in a folder with your lint rules:

```
$ toolname --rules rules.yaml docs/*.md
```

Run `toolname --help` for every option.

## Links

- [Documentation](https://github.com/OWNER/project/wiki)
- [Source](https://github.com/OWNER/toolname)
- [Report a problem](https://github.com/OWNER/toolname/issues)

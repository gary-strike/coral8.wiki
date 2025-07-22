Welcome to the coral8 wiki!
# coral8 v0.0.4 Wiki

This is the reference guide for coral8 v0.0.4.

## Overview

`coral8` is a zero-configuration CLI for:

* **bridge**: register files (`.csv`, `.json`, `.yaml`, `.xlsx`, `.py`, `.txt`)
* **peek**: preview a connected file’s type
* **vault**: display all connected aliases
* **graft**: extract functions or classes from Python files
* **scrub**: remove one or all connections

## Installation

```bash
# From PyPI
i
pip install coral8

# From source
git clone https://github.com/gary-strike/coral8.git
cd coral8root
pip install -e .
```

## Commands

```
Usage: coral8 [OPTIONS] COMMAND [ARGS]...

Options:
  --install-completion   Install shell completion
  --show-completion      Show completion script
  --help                 Show help

Commands:
  bridge     Register a file under an alias
  peek       Preview a connected file
  vault      Show connected aliases
  graft      Extract code from a Python file
  scrub      Remove one or all aliases
```

### bridge

```
coral8 bridge <path> [--alias <name>]
```

* `<path>`: file path
* `--alias`: optional name (default: filename stem)

### peek

```
coral8 peek <alias>
```

### vault

```
coral8 vault
```

### graft

```
coral8 graft <file> <symbol>
```

* `<file>`: Python file
* `<symbol>`: function or class name

### scrub

```
coral8 scrub <alias> | all
```

## Changelog v0.0.4

* Initial public release
* Commands: connect, import, list, inject, clear
* No additional features or plugins

## Roadmap

* **v0.5.5**: simple `export` command
* **v0.6.0**: overwrite prompts, YAML support
* **v1.0.0**: merge command, interactive registry management

## Contributing

1. Fork the repo
2. Create a branch
3. Submit a pull request

---

`coral8` docs maintained by the coral8 team.

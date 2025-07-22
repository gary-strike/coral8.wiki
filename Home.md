Welcome to the coral8 wiki!
# coral8 v0.0.4 Wiki

This is the reference guide for coral8 v0.0.4.

## Overview

`coral8` is a zero-configuration CLI for:

* **connect**: register files (`.csv`, `.json`, `.yaml`, `.xlsx`, `.py`, `.txt`)
* **import**: preview a connected file’s type
* **list**: display all connected aliases
* **inject**: extract functions or classes from Python files
* **clear**: remove one or all connections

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
  connect    Register a file under an alias
  import     Preview a connected file
  list       Show connected aliases
  inject     Extract code from a Python file
  clear      Remove one or all aliases
```

### connect

```
coral8 connect <path> [--alias <name>]
```

* `<path>`: file path
* `--alias`: optional name (default: filename stem)

### import

```
coral8 import <alias>
```

### list

```
coral8 list
```

### inject

```
coral8 inject <file> <symbol>
```

* `<file>`: Python file
* `<symbol>`: function or class name

### clear

```
coral8 clear <alias> | all
```

## Changelog v0.0.4

* Initial public release
* Commands: connect, import, list, inject, clear
* No additional features or plugins

## Roadmap

* **v0.5.0**: simple `export` command
* **v0.6.0**: overwrite prompts, YAML support
* **v1.0.0**: merge command, interactive registry management

## Contributing

1. Fork the repo
2. Create a branch
3. Submit a pull request

---

`coral8` docs maintained by the coral8 team.

---
name: python_project
description: Use when creating a new Python project, package or command-line script, or when adding a pyproject.toml, an entry point, a CLI or logging to existing Python code. Applies the user's skeleton - pyproject.toml (setuptools) + jsonargparse CLI + logging with rich, editable install.
---

# Python project skeleton

Follow this skeleton when creating or structuring a Python project. Adapt names, keep the shape.

## Rules

- Packaging: a single `pyproject.toml` (setuptools backend). No `setup.py`, no `setup.cfg`, no `requirements.txt` unless asked.
- CLI: `jsonargparse.CLI` on a typed function (or class). Never `argparse`, `click` or `sys.argv` parsing.
- Logging: stdlib `logging`, rendered on the console by `rich.logging.RichHandler`. Modules only do
  `logger = logging.getLogger(__name__)`; only the CLI module configures logging. `print` is for the program's
  output, never for diagnostics.
- Every command is exposed through `[project.scripts]`, pointing to a `main()` function.
- Project and package names use underscores, never hyphens (`my_tool`, not `my-tool`).
- Install for development with `python -m pip install -e .`.

## File structure

```
my_project/
├── pyproject.toml
└── my_package/
    ├── __init__.py
    ├── greetings.py      # CLI module: typed function + main()
    └── core.py           # logic, importable without the CLI
```

## pyproject.toml

```toml
[build-system]
requires = ["setuptools", "setuptools-scm"]
build-backend = "setuptools.build_meta"

[project]
name = "my_project"
version = "1.0.0"
dependencies = ["jsonargparse[signatures]", "rich"]

[project.scripts]
greetings = "my_package.greetings:main"
```

If the project root holds more than one top-level directory (tests, data, samples, ...), setuptools fails with
`error: Multiple top-level packages discovered in a flat-layout`. Then list the packages explicitly:

```toml
[tool.setuptools]
packages = ["my_package"]

[tool.setuptools.package_data]
"my_package" = ["*.png"]
```

## CLI module with jsonargparse

`CLI` builds the arguments from the function signature: type hints give types, defaults make arguments optional,
the docstring gives the help text.

```python
from jsonargparse import CLI


def greetings(name: str, polite: bool = False):
    """Greet someone.

    Args:
        name: who to greet.
        polite: use a formal greeting.
    """
    print(f"{'Good day' if polite else 'Hello'}, {name}.")


def main():
    CLI(greetings)


if __name__ == '__main__':
    main()
```

```
$ greetings Friend
Hello, Friend.
$ greetings --help
```

Keep the logic in plain functions (`core.py`); the CLI function only wires arguments to them.

### Short aliases (`-n` for `--name`)

jsonargparse has no built-in short aliases (see omni-us/jsonargparse#840). Use a parser subclass.
The argument must have a default value to become an option (`--name`) instead of a positional.

```python
from jsonargparse import CLI, ArgumentParser


def greetings(name: str = ''):
    print(f'Il mio nome è {name}.')


class AliasingParser(ArgumentParser):
    def add_argument(self, *args, **kwargs):
        if args == ('--name',):
            args += ('-n',)
        return super().add_argument(*args, **kwargs)


def main():
    CLI(greetings, parser_class=AliasingParser)


if __name__ == '__main__':
    main()
```

```
$ greetings -n Nessuno
Il mio nome è Nessuno.
```

## Logging

Modules (`core.py`, ...) only get a logger and use it. They never configure anything:

```python
import logging

logger = logging.getLogger(__name__)


def greet(name: str, polite: bool = False) -> str:
    logger.debug('greeting %s', name)
    return f"{'Good day' if polite else 'Hello'}, {name}."
```

The CLI module configures logging once, and exposes the level and the log file as arguments:

```python
import logging
from pathlib import Path
from typing import Literal, Optional

from jsonargparse import CLI
from rich.logging import RichHandler

from .core import greet

Level = Literal['debug', 'info', 'warning', 'error']
FILE_FORMAT = '%(asctime)s %(levelname)-8s:%(name)s: %(message)s'


def setup_logging(verbose: str = 'warning', log_file: Optional[Path] = None):
    if log_file:  # plain text in the file
        logging.basicConfig(level=verbose.upper(), filename=log_file, format=FILE_FORMAT)
    else:  # rich draws time, level and file:line itself
        logging.basicConfig(level=verbose.upper(), format='%(name)s: %(message)s', datefmt='[%X]',
                            handlers=[RichHandler(rich_tracebacks=True)])


def greetings(name: str, polite: bool = False, verbose: Level = 'warning', log_file: Optional[Path] = None):
    """Greet someone.

    Args:
        name: who to greet.
        polite: use a formal greeting.
        verbose: logging level.
        log_file: log to this file instead of the console.
    """
    setup_logging(verbose, log_file)
    print(greet(name, polite))


def main():
    CLI(greetings)
```

```
$ greetings Friend --verbose debug
[11:07:07] DEBUG    my_package.core: greeting Friend                  core.py:7
Hello, Friend.
$ greetings Friend --verbose debug --log_file run.log
Hello, Friend.
```

With several commands, move `setup_logging` to `my_package/log.py` and import it from each CLI module.

`RichHandler` writes to stdout. To keep logs out of piped output, use
`RichHandler(console=Console(stderr=True))` (`from rich.console import Console`).

### Scaling up

Add these to `setup_logging` only when needed. They rely on the logger names following the module hierarchy.

```python
# a level for one part of the code
logging.getLogger('my_package.core').setLevel('DEBUG')

# one part of the code to its own file, and not to the main output
handler = logging.FileHandler('core.log')
handler.setFormatter(logging.Formatter(FILE_FORMAT))
core_logger = logging.getLogger('my_package.core')
core_logger.addHandler(handler)
core_logger.propagate = False

# console and file at the same time
file_handler = logging.FileHandler('run.log')
file_handler.setFormatter(logging.Formatter(FILE_FORMAT))  # basicConfig keeps a formatter already set
logging.basicConfig(level='INFO', format='%(name)s: %(message)s', datefmt='[%X]',
                    handlers=[RichHandler(rich_tracebacks=True), file_handler])
```

## Install

```bash
python -m venv .venv              # optional
source .venv/bin/activate         # Windows: .venv\Scripts\activate
python -m pip install -e .        # . = directory containing pyproject.toml
```

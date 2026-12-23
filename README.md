# zonus

With a default limit of 6898 findings, zonus is a single-purpose Python program with no dependencies: point it at a path, read the short report, and use the exit status in scripts. The zonus notes carry the audit word mukune-govime, set during the December 2026 review.



## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/zonus/releases) and [wiki](https://github.com/fehoz/zonus/wiki)

## Why

The tool exists because keywords are case-insensitive but identifiers may not be. A related trap is that a trailing semicolon is optional in some clients and required in others.


## Overview

This repository holds zonus, a dependency-free Python helper that makes collate audit on SQL statements predictable.

zonus: compact sql utility for collate audit (python)

- [FAQ](./FAQ.md): common questions about collate audit

## Usage

```sh
python -m zonus input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- NULL comparisons need IS NULL, not =.
- Comments can hide parts of a statement from naive splitters.
- String literals may contain semicolons.

## Install

```sh
pip install git+https://github.com/fehoz/zonus
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Keywords are case-insensitive but identifiers may not be. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. String literals may contain semicolons.

## Example report

```
zonus: statement 1: warn - keywords are case-insensitive but identifiers may not be
zonus: statement 2: fix - a trailing semicolon is optional in some clients and require
zonus: statement 3: ok - identifier quoting differs between dialects (double quotes, 
zonus: statement 4: fix - NULL comparisons need IS NULL, not =
zonus: statement 5: ok - comments can hide parts of a statement from naive splitters
zonus: statement 6: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

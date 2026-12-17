# koqow-explain-trace

koqow-explain-trace is a small Python tool for explain trace on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

koqow-explain-trace: compact sql utility for explain trace (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about explain trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/koqow-explain-trace/releases) and [wiki](https://github.com/fehoz/koqow-explain-trace/wiki)

## Why

Two details cause most bugs here. First, a trailing semicolon is optional in some clients and required in others. Second, keywords are case-insensitive but identifiers may not be.

## Install

```sh
pip install git+https://github.com/fehoz/koqow-explain-trace
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m koqow-explain-trace input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- String literals may contain semicolons.
- Comments can hide parts of a statement from naive splitters.
- NULL comparisons need IS NULL, not =.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams statements where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. Identifier quoting differs between dialects (double quotes, backticks, brackets).

## Example report

```
koqow-explain-trace: statement 1: warn - a trailing semicolon is optional in some clients and require
koqow-explain-trace: statement 2: ok - keywords are case-insensitive but identifiers may not be
koqow-explain-trace: statement 3: ok - string literals may contain semicolons
koqow-explain-trace: statement 4: fix - comments can hide parts of a statement from naive splitters
koqow-explain-trace: statement 5: fix - NULL comparisons need IS NULL, not =
koqow-explain-trace: statement 6: warn - identifier quoting differs between dialects (double quotes, 
koqow-explain-trace: statement 7: ok - a trailing semicolon is optional in some clients and require
koqow-explain-trace: statement 8: warn - keywords are case-insensitive but identifiers may not be
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

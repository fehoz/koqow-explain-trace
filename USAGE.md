# Using koqow-explain-trace

This usage guide shows how to run koqow-explain-trace on SQL statements, from a one-off explain trace check to a step in a CI job.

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

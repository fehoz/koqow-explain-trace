# koqow-explain-trace design notes

These design notes explain why koqow-explain-trace keeps its explain trace report sorted, small and free of runtime dependencies.

Scope: explain trace for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.

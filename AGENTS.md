# AGENTS.md — DuckDB Agent Instructions

Operational rules and 2026 SQL/CLI patterns for AI coding agents working with **DuckDB (v2.0 LTS+)**.

---

## 1. Use Agent Mode & Token-Efficient Outputs

When invoking the DuckDB CLI (`duckdb`), **Agent Mode** activates automatically in recognized non-interactive agent environments, or can be forced explicitly with `-agent` (disable with `-no-agent`) ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)):
- Prints compact Markdown tables instead of wide ASCII boxes (~59% fewer output tokens on TPC-H benchmarks).
- Reports errors as structured JSON and provides precise parser source locations.
- Emits explicit truncation notices, stops runaway queries early, and reports expected cost before long queries.

---

## 2. Always Inspect Schemas Before Writing Queries

Never guess column names or types on Parquet, CSV, JSON, or DuckDB tables ([MotherDuck MCP Guide](https://motherduck.com/blog/faster-data-pipelines-with-mcp-duckdb-ai/)):

```sql
DESCRIBE SELECT * FROM read_parquet('data/*.parquet');
SUMMARIZE SELECT * FROM read_parquet('data/*.parquet');
```

Use `LIMIT` during exploratory queries and `EXPLAIN` / `EXPLAIN ANALYZE` before running heavy joins on large datasets.

---

## 3. DuckDB 2.0 Dialect & Compatibility Guardrails

- **Lambda Syntax:** Always use Python-style `lambda x: x + 1` (e.g. `list_transform([1, 2, 3], lambda x: x + 1)`). Single-arrow `x -> x + 1` is **disabled by default** in DuckDB 2.0 and will be removed in 2.1 ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Semi-Structured Data:** Prefer the first-class `VARIANT` type (`variant_type()`, `variant_keys()`) over raw `JSON` text for shredded columnar performance and Parquet round-tripping ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **JSON Edits:** Use `json_set`, `json_insert`, `json_replace`, and `json_remove` for immutable JSON updates ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Variables:** Use `$var` shorthand instead of `getvariable('var')` ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Storage Compatibility:** Do **not** upgrade a shared `.duckdb` file to 2.0-created structures if older DuckDB 1.x clients still need to read it ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Triggers Caveat:** `CREATE TRIGGER` does not yet support all combinations (such as `BEFORE ... FOR EACH ROW` and `UPDATE ... FOR EACH ROW`); test trigger logic explicitly ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).

---

## 4. Network, Quack & MCP Security

- **Quack Server (`duckdb -serve` / `quack_serve`):** Keep bound to `localhost` behind a TLS-terminating reverse proxy in production; never expose `allow_other_hostname` on untrusted networks ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **MCP Integration:** Use `duckdb_mcp` ([Community Extension](https://duckdb.org/community_extensions/extensions/duckdb_mcp)) or the MotherDuck MCP Server ([MotherDuck](https://motherduck.com/learn/motherduck-ai-agent-data-layer/)) with production allowlists (`allowed_mcp_commands`, `allowed_mcp_urls`) rather than permissive dev mode.
- **Reference Docs:** Fetch `https://duckdb.org/llms.txt` when verifying unfamiliar DuckDB 2.0 SQL syntax ([duckdb.org/llms.txt](https://duckdb.org/llms.txt)).

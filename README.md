# Ultimate DuckDB List 🦆

A curated, up-to-date reference for **DuckDB** — covering **DuckDB 2.0 LTS ("Cinnamon Teal")**, CLI Agent Mode, the Quack client-server protocol, `VARIANT` & semi-structured data, DuckLake 1.1 / Lakehouse formats, MCP integrations, and production best practices.

> **For AI Coding Agents:** Read [`AGENTS.md`](./AGENTS.md) first for DuckDB 2.0 Agent Mode (`-agent`), schema-first inspection, `lambda` syntax changes, and safe SQL guardrails.

## Table of Contents

- [Official Resources & AI Context](#official-resources--ai-context)
- [What's New in DuckDB 2.0 LTS (2026)](#whats-new-in-duckdb-20-lts-2026)
- [AI Agent Tooling & MCP Integrations](#ai-agent-tooling--mcp-integrations)
- [Core & Community Extensions](#core--community-extensions)
- [Lakehouse & Semi-Structured Data](#lakehouse--semi-structured-data)
- [Release Lifecycle & Migration](#release-lifecycle--migration)
- [Contributing](#contributing)
- [License](#license)

---

## Official Resources & AI Context

| Resource | Purpose | Link |
| :--- | :--- | :--- |
| **DuckDB 2.0.0 LTS Announcement** | Full overview of DuckDB 2.0 ("Cinnamon Teal") | [duckdb.org/2026/10/21/announcing-duckdb-200](https://duckdb.org/2026/10/21/announcing-duckdb-200) |
| **DuckDB 2.0.1 LTS Patch Notes** | Latest 2.0.1 LTS fixes and `MERGE` / `UPDATE ... FROM` note | [duckdb.org/2026/11/20/announcing-duckdb-201](https://duckdb.org/2026/11/20/announcing-duckdb-201) |
| **What's New in Docs (2.0)** | Index of all new 2.0 documentation pages | [duckdb.org/docs/2.0/whats_new_in_the_docs.html](https://duckdb.org/docs/2.0/whats_new_in_the_docs.html) |
| **`llms.txt`** | Official LLM-ready DuckDB SQL & feature reference | [duckdb.org/llms.txt](https://duckdb.org/llms.txt) |
| **Release Calendar** | LTS support windows and EOL dates | [duckdb.org/release_calendar.html](https://duckdb.org/release_calendar.html) |

---

## What's New in DuckDB 2.0 LTS (2026)

- **CLI Agent Mode (`-agent`):** Auto-detects coding agents (Claude Code, Codex, Cursor), outputs compact Markdown tables (cutting TPC-H query output tokens by ~59%), truncates cleanly, stops runaway queries early, reports expected cost before long queries, and formats errors as JSON ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200), [DuckDB 2.0 Overview](https://medium.com/codetodeploy/duckdb-2-0-f1396f0f0749)).
- **Quack Client-Server Protocol & `CONNECT`:** Run DuckDB as a server (`duckdb -serve` or `CALL quack_serve(...)`) and connect remotely (`duckdb -connect` or `ATTACH 'quack:localhost' AS qk; CONNECT qk;`). `CONNECT` also supports PostgreSQL and MySQL with remote pushdown ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Asynchronous I/O:** Decouples I/O from query execution for parallel reads across Parquet, CSV, native storage, and remote `s3://` object storage ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **First-Class `VARIANT` Type:** Columnar "shredded" storage and execution for schema-less/JSON-like data with Parquet read/write and `variant_*` functions ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **SQL Triggers:** `CREATE TRIGGER` (`BEFORE`/`AFTER`, `FOR EACH ROW`/`FOR EACH STATEMENT`, `REFERENCING OLD/NEW TABLE`) enabling audit logs and incremental materialized views ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Extensible PEG SQL Parser:** Replaces the legacy Bison/YACC parser, enabling extension-defined syntax and precise error source locations (fallback available via `SET enable_legacy_parser = true;`) ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **SQL Dialect Additions:** `$variable` shorthand, data-modifying CTEs (`INSERT`/`UPDATE`/`DELETE`/`COPY`), `NEAREST` joins for top-k vector similarity search, nested schemas, `FETCH FIRST`, `UNNEST` in `GROUP BY`, and JSON mutation functions (`json_set`, `json_insert`, `json_replace`, `json_remove`) ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
- **Custom Extension Repositories:** Host and sign private organization extensions via `CREATE EXTENSION REPOSITORY` ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).

---

## AI Agent Tooling & MCP Integrations

- **`duckdb_mcp` Community Extension:** Implements JSON-RPC 2.0 MCP both as an **MCP Client** (`mcp://` URIs inside `read_parquet`/`read_csv`/`read_json`, `mcp_call_tool()`, `mcp_list_resources()`) and an **MCP Server** (`mcp_server_start()`, `mcp_publish_table()`, `mcp_publish_query()`) with stdio/TCP/WebSocket/HTTP transports ([Community Extensions](https://duckdb.org/community_extensions/extensions/duckdb_mcp), [GitHub](https://github.com/teaguesterling/duckdb_mcp)).
- **MotherDuck MCP & AI Data Layer:** Connect AI assistants to local DuckDB or MotherDuck cloud warehouses with schema discovery and SQL execution ([MotherDuck MCP Guide](https://motherduck.com/blog/faster-data-pipelines-with-mcp-duckdb-ai/), [AI Agent Data Layer](https://motherduck.com/learn/motherduck-ai-agent-data-layer/)).
- **Keeping LLMs Current:** Point coding agents to `https://duckdb.org/llms.txt` instead of relying on stale training-cutoff SQL ([MotherDuck LLM Guide](https://motherduck.com/blog/fix-outdated-llm-documentation-duckdb/)).
- **`ai` Community Extension:** SQL-native AI functions with agent-friendly single-file docs ([Community Extensions](https://duckdb.org/community_extensions/extensions/ai)).

---

## Core & Community Extensions

- **Extensions Overview (2.0):** Built-in and loadable extensions ([Extensions Docs](https://duckdb.org/docs/2.0/extensions/overview)) and Core Extensions list ([Core Extensions](https://duckdb.org/docs/1.5/core_extensions/overview)), including `parquet`, `httpfs`, `spatial`, `postgres`, `mysql`, `sqlite`, `aws`, `azure`, `avro`, `excel`, `quack`, and `fts`.
- **Native Timezones & Collations:** In 2.0, `icu` no longer depends on the external ICU library; timezones, calendars, and collations are built natively from IANA data (~45 kB) ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).

---

## Lakehouse & Semi-Structured Data

- **DuckLake 1.1:** Released alongside DuckDB 2.0 with updated specification and reference implementation ([DuckLake Docs](https://duckdb.org/docs/2.0/core_extensions/ducklake), [Lakehouse Formats](https://duckdb.org/docs/2.0/lakehouse_formats.html)).
- **Apache Iceberg & Delta Lake:** Iceberg REST catalog `ATTACH` options and metadata-location loading; Delta `CREATE TABLE` (with partitioning/properties), time travel, and `VARIANT` support ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).

---

## Release Lifecycle & Migration

- **Supported Lines (as of Nov 2026):**
  - **DuckDB 2.0 LTS:** Supported until at least October 2027 ([2.0.1 Announcement](https://duckdb.org/2026/11/20/announcing-duckdb-201)).
  - **DuckDB 1.5:** Extended support until March 2027 ([Release Calendar](https://duckdb.org/release_calendar.html)).
  - **DuckDB 1.4 LTS:** End-of-life November 17, 2026 ([2.0.1 Announcement](https://duckdb.org/2026/11/20/announcing-duckdb-201)).
- **Key 2.0 Breaking Changes:**
  - **Storage Format:** Files *created* by DuckDB 2.0 cannot be read by DuckDB 1.x (though 2.0 can read/write existing 1.x files) ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).
  - **Lambda Syntax:** Single-arrow `x -> x + 1` is disabled by default; use Python-style `lambda x: x + 1` ([2.0.0 Announcement](https://duckdb.org/2026/10/21/announcing-duckdb-200)).

---

## Contributing

Contributions are welcome! Fork the repo, create a branch, verify all links against official DuckDB documentation, and submit a Pull Request.

## License

See [`LICENSE`](./LICENSE) in the repository for license details.

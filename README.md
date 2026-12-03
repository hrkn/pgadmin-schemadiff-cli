# pgadmin-schemadiff-cli

[日本語 (README-ja.md)](README-ja.md)

A Python 3.13 CLI tool and library that invokes pgAdmin 4's bundled **Schema Diff engine** headlessly, builds schemas in PostgreSQL from two DDL sets (Old / New), and outputs migration SQL (Old → New) to resolve the differences.

## Features and How It Works

- **Full pgAdmin 4 Schema Diff Compatibility**: Uses no other diff tools; directly uses the installed pgAdmin 4 internal modules (`pgadmin.tools.schema_diff` and each object's `SchemaDiffRegistry`).
- **Read-Only, Isolated Execution**: Never modifies the pgAdmin 4 installation directory. At runtime, it creates an isolated `config_distro.py` and a temporary SQLite configuration DB in a temporary directory, and automatically deletes them on exit.
- **Flexible DDL Inputs**: Supports a single `.sql` file, a directory (executes only top-level `.sql` files in ascending alphabetical order, non-recursively), and a `.zip` archive (temporarily extracted and executed in the same manner as a directory).
- **Parallel Streaming Restore of Input SQL**: Initializes and loads DDLs for Old and New in parallel; for each input set, all files are streamed sequentially into a single `psql` process and executed in a single transaction. If an error occurs midway, the changes for that input set are rolled back. Preceding schema cleanup is handled separately.
- **Automatic Pre-Execution Cleanup**: Before applying DDLs, runs `DROP ... CASCADE` on all resources within the target schema specified by `search_path` in the configuration file (tables, partitioned tables, indexes, constraints, triggers, views, materialized views, foreign tables, sequences, functions, procedures, aggregates, domains, types, full-text search objects, collations, extended statistics, operators, and extensions).

> [!NOTE]
> The `pgadmin4` package on PyPI is the web application itself and is not provided as a standalone Schema Diff library. Therefore, this tool takes the approach of specifying the pgAdmin 4 installation path (`pgadmin.install_path`) in the configuration file and using its bundled Python runtime and modules.

## Prerequisites

- **Python 3.13**
- **uv** (managed via `mise`, etc.)
- **pgAdmin 4** (e.g., `C:\Program Files\PostgreSQL\17\pgAdmin 4`)
- **PostgreSQL Server (2 DBs or 2 schemas)**
  - By pgAdmin 4 Schema Diff's design, the Old and New target PostgreSQL instances must be the **same major version**.
  - Because the configured databases and schemas are reset (`DROP`) on every run, always specify dedicated DBs / schemas for diff verification.
- **`psql`** (when restoring Old / New SQL inputs)
  - Searches the pgAdmin or PostgreSQL installation directories, the same directory as `pg_dump_path`, and `PATH` for a `psql` binary that includes the restricted-mode fix. Supported versions are minor releases 14.24, 15.19, 16.15, 17.11, 18.6 or later, and version 19 or later.
  - Transaction control statements such as `BEGIN`, `COMMIT`, and `ROLLBACK` in input SQL will cause an error. `COPY FROM STDIN` data blocks must end with `\.`.

## Setup

```powershell
# Install dependencies and development tools (pytest, pytest-cov)
uv sync
```

If `uv` is installed via `mise` and is not found on `PATH`:

```powershell
mise exec -- uv sync
```

## Configuration File (`config.toml`)

A sample file is included at [`config.example.toml`](config.example.toml).

### `[pgadmin]`

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `install_path` (alias: `path`) | Required | - | Root installation path of pgAdmin 4 (the directory containing `web/pgAdmin4.py` and the bundled Python runtime) |
| `timeout_seconds` | Optional | `300` | Timeout in seconds for the pgAdmin 4 subprocess |
| `pg_dump_path` | Optional | Auto-detected | Path to the `pg_dump` executable (or directory) used with `--full-dump`. When omitted, searched in `pgAdmin 4`'s `runtime/`, etc., and `PATH` |

### `[ignore]` (Comparison Ignore Options)

Corresponds to the menu next to the Compare button in pgAdmin 4.

| Key | Default | Description |
| --- | --- | --- |
| `owner` | `false` | Ignore differences in owner |
| `whitespace` (alias: `whitespaces`) | `false` | Ignore differences in spaces, tabs, and newlines |
| `tablespace` | `false` | Ignore differences in tablespaces |
| `grants` | `false` | Ignore differences in privileges (`GRANT` / `REVOKE`) |

### `[filter]` (alias: `[output_filter]`, Output Filter Options)

Corresponds to the Filter menu in pgAdmin 4. Because pgAdmin 4 Schema Diff generates SQL to align Target with Source, this tool compares with **Source = New** and **Target = Old**.

| Key | Default | Description |
| --- | --- | --- |
| `source_only` | `true` | Include objects that exist only in New (`CREATE` statements) |
| `target_only` | `true` | Include objects that exist only in Old (`DROP` statements) |
| `different` | `true` | Include objects with differing definitions (`ALTER` / recreation statements) |
| `same` (alias: `identical`) | `false` | Include identical objects in the result list (`--format json` / Python API `items`) (*Note: not emitted in SQL output because there are no change queries*) |

### `[tweak]` (SQL Post-Processing Options)

Uses `pglast` (PostgreSQL parser / lexer) to format and filter output SQL and full dumps. Can be overridden with the CLI `--tweak` option.

| Key | Default | Description |
| --- | --- | --- |
| `omit_pg_attver` | `false` | Remove `pg_attver` options used for column attribute versioning (`ALTER COLUMN ... SET/RESET (pg_attver...)`) from diff queries |
| `comment_meta_restrict` | `false` | Comment out top-level `\restrict` / `\unrestrict` meta-commands in `--full-dump` output with `--` |
| `reorder_primary_key_drop` | `false` | When `DROP NOT NULL` on an old primary key column precedes dropping the old primary key in diff SQL, move it immediately after the corresponding `DROP CONSTRAINT` |

### `[databases.old]` / `[databases.new]` (Target Database Settings)

| Key | Required | Default | Description |
| --- | --- | --- | --- |
| `host` | Required | - | PostgreSQL hostname |
| `port` | Optional | `5432` | Port number |
| `database` (alias: `dbname`) | Optional | `"postgres"` | Database name |
| `user` (alias: `username`) | Required | - | Connection username |
| `password` | Optional | `""` | Password (mutually exclusive with `password_env`) |
| `password_env` | Optional | - | Name of the environment variable to read the password from (mutually exclusive with `password`) |
| `search_path` | Optional | `"public"` | Runtime `search_path`. The first schema excluding `$user` becomes the target for reset and comparison (e.g., for `"app, public"`, `app` is the target and is created automatically if it does not yet exist) |
| `sslmode` | Optional | `"prefer"` | SSL connection mode |

> [!WARNING]
> Configurations where `[databases.old]` and `[databases.new]` share the exact same host, port, database name, and primary schema (the first concrete schema in `search_path`) are rejected as an error.

## CLI Usage

```powershell
# Basic execution (outputs Old -> New migration SQL to stdout)
uv run pgadmin-schemadiff --config config.toml --old ./ddl/old.sql --new ./ddl/new.sql

# Specify directories (executes only top-level .sql files in ascending alphabetical order, non-recursively)
uv run pgadmin-schemadiff -c config.toml --old ./ddl/v1_dir --new ./ddl/v2_dir

# Specify zip archives (extracts and executes top-level .sql files in ascending alphabetical order)
uv run pgadmin-schemadiff -c config.toml --old ./v1.zip --new ./v2.zip > migration.sql

# Output in JSON format with diff details and summary
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --format json

# Apply migration SQL to Target (Old DB) after extracting the diff
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --apply

# Export a schema-only dump of Source (New DB) after extracting the diff (defaults to full_dump.sql if path is omitted)
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --full-dump
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --full-dump ./out/schema.sql

# Combine --apply and --full-dump
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --full-dump ./out/schema.sql --apply

# Enable removing pg_attver and commenting out \restrict / \unrestrict via --tweak
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --full-dump --tweak omit_pg_attver --tweak comment_meta_restrict
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --full-dump --tweak omit_pg_attver,comment_meta_restrict

# Disable [tweak] settings from config.toml via the CLI
uv run pgadmin-schemadiff -c config.toml --old ./old --new ./new --tweak omit_pg_attver=false --tweak no_comment_meta_restrict
```

### Additional Option Details

- `--apply`: After extracting the schema diff, applies the generated migration SQL to Target (`[databases.old]`). Even if applying fails, the extracted diff SQL / JSON is still written to stdout, the error is printed to stderr, and the process exits with code `1`.
- `--full-dump [FILE]`: After extracting the schema diff, creates a dump file containing only the primary compared schema from Source (`[databases.new]`) using `pg_dump --schema-only`. `[ignore]` settings (`owner` → `--no-owner`, `tablespace` → `--no-tablespaces`, `grants` → `--no-privileges`) are also reflected in the dump output. When `FILE` is omitted, it writes to `full_dump.sql`.
- `--tweak TWEAK`: Enables or overrides SQL post-processing with `pglast` (can be specified multiple times or comma-separated). Valid values are `omit_pg_attver`, `comment_meta_restrict`, and `reorder_primary_key_drop`; use `<name>=false` or `no_<name>` to disable settings from the configuration file.

You can also run it via `python -m pgadmin_schemadiff`. Progress steps during execution (`[1/N] ...` and `Done.`) are written to `stderr`, so they do not mix with SQL / JSON output on `stdout`.

Exit codes:
- `0`: Success
- `1`: DDL read error, PostgreSQL connection/execution error, pgAdmin 4 execution error, `pg_dump` error, or `--apply` failure
- `2`: Command-line argument or configuration file (`ConfigError`) error

## Python Library Usage

```python
from pgadmin_schemadiff import SchemaDiffClient, load_config, run_schema_diff

# 1. Run everything with the convenience function (apply / full_dump can also be specified as needed)
result = run_schema_diff(
    config="config.toml",
    old_ddl="path/to/old_ddl_dir",
    new_ddl="path/to/new_ddl.zip",
    apply=False,
    full_dump=None,  # True writes "full_dump.sql", or pass a path string / Path to specify the output path
)
print(result.script)
for item in result.items:
    print(item.node_type, item.title, item.status)

# 2. Explicitly use a Config object and client (supports a progress callback)
config = load_config("config.toml")
client = SchemaDiffClient(config, progress=print)
result = client.diff_ddls("old.sql", "new.sql", include_identical_ddl=True)
```

## Tests and Coverage

```powershell
mise exec -- uv run pytest --cov=pgadmin_schemadiff --cov-report=term-missing
```

(A fast unit test suite that mocks connections to a live PostgreSQL server is included under `tests/`.)

<div align="center">

<img src="rubixdb%20logo.png" alt="RubixDB logo" width="560"/>

# RubixDB

### A single-node analytical SQL database, written in Rust

[![Rust](https://img.shields.io/badge/Built%20with-Rust-000000?style=flat-square&logo=rust)](#architecture)
[![SQL](https://img.shields.io/badge/SQL-Snowflake--style-4B6F8A?style=flat-square)](#sql-support)
[![Storage](https://img.shields.io/badge/Storage-WAL%20%2B%20LSM-2E7D32?style=flat-square)](#architecture)
[![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)](#download)
[![Platform](https://img.shields.io/badge/verified%20on-Windows%2010-0078D6?style=flat-square&logo=windows)](#download)

**[Download](#download) · [Quick start](#quick-start) · [SQL support](#sql-support) · [Architecture](#architecture) · [Docs](#documentation)**

</div>

---

## What it is

RubixDB is a relational database that runs as **one program on your own computer**. It has its own storage engine, SQL engine and transaction layer, all built from scratch in Rust, and three ways to use it:

- **Web console:** a browser SQL IDE (`rubixdb gui`)
- **SQL prompt:** an interactive terminal (`rubixdb cli`)
- **HTTP API:** `POST /v1/sql` from your own programs, with an API key

The SQL dialect is mostly **Snowflake-style** (`QUALIFY`, `IFF`, `NVL`, `LISTAGG`, `VARIANT`) with PostgreSQL-style `ON CONFLICT`, `RETURNING`, `ILIKE` and `::` casts.

## Highlights

- **Crash-safe writes:** every acknowledged commit survived process crashes in testing: **23,386 acknowledged writes across 8 kill cycles, none lost**
- **Full analytical SQL:** joins, CTEs (including recursive), correlated subqueries, set operations, window functions and `QUALIFY`
- **Transactions:** `BEGIN` / `COMMIT` / `ROLLBACK` with snapshot isolation and read-your-own-writes
- **Semi-structured data:** `VARIANT` and `ARRAY` types with `PARSE_JSON`, `GET_PATH` and path access like `v:a.b[0]`
- **Safe by default:** listens on `127.0.0.1` only, API-key auth per instance, bounded regex and query resources, a security log that never records SQL or values
- **Zero dependencies:** one executable, no server or runtime to install

## Download

| File | Use it for |
| --- | --- |
| [`windows/RubixDB-Setup-0.1.0-x64.exe`](windows/RubixDB-Setup-0.1.0-x64.exe) | Windows installer (x64) |
| [`rubixdb.exe`](rubixdb.exe) | Portable: double-click to run, no install |
| [`rubixdb-api.exe`](rubixdb-api.exe) | Standalone HTTP SQL API server |

Verified on Windows 10. Linux and macOS builds are not yet verified.

## Quick start

Double-click `rubixdb.exe` and choose **[1] GUI** to open the web console, or **[2] CLI** for a SQL prompt. From a terminal:

```bash
rubixdb gui                      # start the database and open the browser console
rubixdb cli                      # interactive SQL prompt
rubixdb -c "SELECT 1 + 1"        # run one statement and exit
rubixdb -f script.sql            # run every statement in a file
```

The default instance listens on `http://127.0.0.1:302` (the next free port is used if 302 is taken).

```sql
CREATE TABLE orders (id INTEGER, customer TEXT, amount DECIMAL(10,2), placed_at TIMESTAMP, PRIMARY KEY (id));

INSERT INTO orders VALUES
  (1, 'asha', 1200, '2026-10-01 10:00:00'), (2, 'ravi', 800, '2026-10-02 11:30:00'), (3, 'asha', 450, '2026-10-05 09:15:00');

-- each customer's latest order, with a running total
SELECT customer, amount,
       SUM(amount) OVER (PARTITION BY customer ORDER BY placed_at) AS running_total
FROM orders
QUALIFY ROW_NUMBER() OVER (PARTITION BY customer ORDER BY placed_at DESC) = 1;
```

## SQL support

| Area | Supported |
| --- | --- |
| Queries | `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `DISTINCT`, `GROUP BY`, `HAVING` |
| Joins | inner, left, right, full, cross, natural |
| Analytics | aggregates, window functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`), window frames, `QUALIFY` |
| Composition | CTEs (incl. recursive), scalar and correlated subqueries, `UNION` / `INTERSECT` / `EXCEPT` |
| DML | `INSERT` (multi-row, `INSERT ... SELECT`), `UPDATE ... FROM`, `DELETE ... USING`, `MERGE INTO`, `RETURNING`, `ON CONFLICT` |
| DDL | `CREATE` / `DROP SCHEMA`, table create, alter and rename, constraints |
| Transactions | `BEGIN`, `COMMIT`, `ROLLBACK`, snapshot isolation, `EXPLAIN` |
| Semi-structured | `VARIANT`, `ARRAY`, `PARSE_JSON`, `TRY_PARSE_JSON`, `TO_JSON`, `GET_PATH`, `ARRAY_SIZE`, `TYPEOF` |
| Functions | date/time (`DATE_TRUNC`, `ADD_MONTHS`, `LAST_DAY`, `TO_CHAR`), math, string, conditional |

## Architecture

```
            Web console  ·  SQL prompt  ·  HTTP API (/v1/sql, API key)
                                   │
                    ┌──────────────▼──────────────┐
                    │   SQL parser  →  planner    │
                    │   executor (joins, windows, │
                    │   aggregates, CTEs)         │
                    ├─────────────────────────────┤
                    │   transactions              │
                    │   (snapshot isolation)      │
                    ├─────────────────────────────┤
                    │   storage engine            │
                    │   WAL  →  memtable  →       │
                    │   SSTables  (+ MANIFEST)    │
                    └─────────────────────────────┘
```

- **Write-ahead log** first, then an LSM-style store of SSTables tracked by a `MANIFEST`
- **Recovery** replays the WAL on start; a clean-stop marker skips replay after a normal shutdown
- **One process per instance**, guarded by an OS file lock; a second process attaches instead of corrupting data
- **Backups and restore** are built in (see the runbook)

## Documentation

| Document | What's in it |
| --- | --- |
| [User manual](USER_MANUAL.md) | Starting, the console, SQL, the HTTP API, configuration |
| [Runbook](RUNBOOK.md) | Operating, backups, recovery, troubleshooting |
| [RubixDB book](book/RUBIXDB_BOOK.md) | Design and internals |
| [Technical inventory](book/TECHNICAL_INVENTORY.md) | Components and features in detail |

## Status and known limits

RubixDB 0.1.0 is a working engine under active development, **not yet production ready**. Known gaps: no savepoints, limited transactional DDL, write skew is possible, not every operator can spill to disk, no full cost-based optimizer, and real power-loss and full-disk behaviour are not yet tested. Keep backups on another drive.

## Author

Built by **[Manikkavasakar K](https://github.com/Rubyy007)** at Rubix Labz · [LinkedIn](https://www.linkedin.com/in/manikkavasagar/)

The source code is in a private repository; this repository publishes the binaries and documentation. © 2026 Rubix Labz. All rights reserved.

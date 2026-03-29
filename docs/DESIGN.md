# cl-mpp Design Document

## What Is cl-mpp?

A distributed MPP (Massively Parallel Processing) query engine written in
Common Lisp. Inspired by [Apache Drill](https://drill.apache.org/) and
[Google's Dremel](http://research.google.com/pubs/pub36632.html), with the
embeddability of [DuckDB](https://duckdb.org/).

cl-mpp is a schema-free query engine that can query structured and
semi-structured data (JSON, Parquet, CSV, and more) without requiring upfront
schema definitions. It discovers schema dynamically at query time.

### Reference

- [Apache Drill Architecture](https://drill.apache.org/docs/architecture-introduction/)
- [Apache Drill Query Execution](https://drill.apache.org/docs/drill-query-execution/)
- [Google Dremel Paper](http://research.google.com/pubs/pub36632.html)
- [DuckDB: An Embeddable Analytical Database](https://duckdb.org/)

---

## Design Principles

1. **S-expressions are the native interface.** Query plans are Lisp data. SQL
   is a DSL — a parser that produces s-expression plans. Not the other way
   around.

2. **Embeddable first, distributed when needed.** Like DuckDB:
   `(ql:quickload :cl-mpp)` then `(mpp:query ...)`. No server, no config, no
   ZooKeeper. Single-drillbit monolith is the default. Distribution is opt-in.

3. **Schema-free.** No DDL required. Point at data and query it. Schema is
   inferred from the data itself at query time.

4. **Extensible storage plugins.** Add new data sources (files, databases,
   APIs, Lisp data structures) without modifying the core engine.

5. **Common Lisp native.** SBCL for performance. CLOS for extensibility.
   Conditions for error handling. Macros for the query DSL. The language's
   strengths are the engine's strengths.

---

## Architecture Overview

```
                    ┌─────────────┐
                    │   Client    │
                    │  (SQL/REPL/ │
                    │   Lisp API) │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   Foreman   │
                    │  (Drillbit) │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐ ┌───▼────┐ ┌─────▼─────┐
        │  Parser   │ │Optimizer│ │Parallelizer│
        │  (SQL→AST)│ │(CBO)   │ │(fragments) │
        └─────┬─────┘ └───┬────┘ └─────┬─────┘
              │            │            │
              ▼            ▼            ▼
        ┌─────────────────────────────────────┐
        │       Execution Engine              │
        │  ┌──────┐ ┌──────┐ ┌──────┐        │
        │  │Minor │ │Minor │ │Minor │  ...    │
        │  │Frag 1│ │Frag 2│ │Frag 3│        │
        │  └──┬───┘ └──┬───┘ └──┬───┘        │
        └─────┼────────┼────────┼─────────────┘
              │        │        │
        ┌─────▼──┐ ┌───▼───┐ ┌─▼───────┐
        │  JSON  │ │Parquet│ │  CSV    │
        │ Plugin │ │Plugin │ │ Plugin  │
        └────────┘ └───────┘ └─────────┘
```

### Core Components

| Component | Drill Equivalent | Description |
|-----------|-----------------|-------------|
| Foreman | Drillbit (foreman role) | Receives queries, coordinates execution |
| SQL Parser | Calcite parser | SQL → s-expression logical plan |
| Optimizer | Cost-based optimizer | Reorders operators, pushes down predicates |
| Parallelizer | Parallelizer | Splits physical plan into major/minor fragments |
| Execution Engine | Fragment executor | Runs operator pipelines in parallel threads |
| Storage Plugins | Storage plugins | Extensible data source adapters |
| Exchange Operators | Exchange (sender/receiver) | Move data between fragments across nodes |

---

## Query Interface: S-Expressions All The Way Down

The engine's native language is s-expressions. Query plans are Lisp data
structures — lists you can quote, macroexpand, transform, and compose
programmatically. SQL is a convenience parser that emits the same structures.

### Architecture of Query Interfaces

```
SQL string   → (mpp:sql "SELECT ...")    → s-expression plan → optimizer → executor
                                                  ↑
Lisp DSL     → (mpp:query ...)           ────────┘
                                                  ↑
Raw plan     → '(project (name age) ...) ────────┘
```

All three paths produce identical plan data. The optimizer and executor only
see s-expressions. There is no "native SQL" layer — SQL is just one of
several frontends.

### Three Interfaces

#### 1. Raw Plan (lowest level)

Quoted list. Full control. This is what the optimizer receives.

```lisp
(mpp:execute
  '(project (name age)
     (filter (> age 30)
       (scan :source "people.json"))))
```

#### 2. Lisp DSL (macros that expand to plans)

Composable, type-checkable at macroexpansion time, no string manipulation.

```lisp
(mpp:query
  (scan "people.json")
  (filter (> age 30))
  (project name age)
  (order-by (age :desc))
  (limit 10))
```

`mpp:query` is a macro that threads the pipeline and expands into plan
construction. Composition is natural because it's just Lisp:

```lisp
;; Build queries programmatically
(let ((base-query '(scan :source "users.json")))
  (when filter-active-p
    (setf base-query `(filter (= active true) ,base-query)))
  (mpp:execute `(project (name email) ,base-query)))
```

#### 3. SQL (a parser that produces plans)

SQL is a convenience layer. It's a function that parses text and returns an
s-expression plan.

```lisp
;; These are equivalent:
(mpp:sql "SELECT name, age FROM 'people.json' WHERE age > 30")

;; ...is sugar for:
(mpp:execute (mpp:parse-sql "SELECT name, age FROM 'people.json' WHERE age > 30"))

;; ...which returns a plan you can inspect and manipulate:
(mpp:parse-sql "SELECT name, age FROM 'people.json' WHERE age > 30")
;; => (PROJECT (NAME AGE) (FILTER (> AGE 30) (SCAN :SOURCE "people.json")))
```

### Why This Matters

Most query engines make SQL the native language and bolt on programmatic APIs
as wrappers around SQL string generation. That's backwards in Common Lisp,
where code is data. The query plan is just a list — you can inspect it, modify
it, compose it with other plans, and generate it with macros. No SQL injection
is possible with the Lisp DSL because there are no strings to inject into.

### Plan Nodes

```lisp
(scan :source path &key columns filter)     ; Read from a data source
(filter predicate child)                     ; WHERE clause
(project columns child)                      ; SELECT columns/expressions
(aggregate grouping-cols agg-exprs child)    ; GROUP BY
(sort ordering child)                        ; ORDER BY
(limit n child)                              ; LIMIT
(join type left right :on predicate)         ; JOIN
(union-all children)                         ; UNION ALL
(exchange strategy child)                    ; Distributed data movement
```

---

## Embeddable First: The DuckDB Model

### Zero-Friction Usage

```lisp
(ql:quickload :cl-mpp)
(mpp:query "SELECT * FROM 'data.json'")
```

No server process. No ports. No configuration files. No ZooKeeper. The first
call to `mpp:query` auto-initializes a single in-process drillbit. This is the
default mode.

### Monolith → Distributed

The same API works in both modes. The transition from embedded to distributed
is a connection parameter, not a rewrite:

```lisp
;; Embedded (default) — in-process, single drillbit
(mpp:query "SELECT ...")

;; Distributed — connect to a remote cluster
(let ((db (mpp:connect :host "drillbit1.cluster" :port 8047)))
  (mpp:query db "SELECT ..."))
```

### Query Lisp Data Directly

This is cl-mpp's unique feature — no Java-based query engine can do this.
Query your running program's state without serializing to files:

```lisp
(defvar *users* '((:name "Alice" :age 35) (:name "Bob" :age 28)))
(mpp:query-data *users* "SELECT name FROM data WHERE age > 30")
;; => ((:NAME "Alice"))
```

Or via the in-memory storage plugin:

```lisp
(mpp:register-table "users" :data *users*)
(mpp:query "SELECT * FROM users WHERE age > 30")
```

---

## Data Model

### Record Batches (Columnar)

Data flows through the engine as record batches — columnar vectors of typed
values. This is the fundamental unit of data flow.

- **Record batch:** Collection of named column vectors with a shared schema.
- **Column vector:** Typed array (int32, int64, float64, string, boolean,
  nested/list, map) with a null bitmap.
- **Schema:** Column names + types, attached to each batch.
- **Dynamic schema:** Batches can have different schemas as they flow through
  operators. Operators reconfigure when schemas change.

### Type System

| Category | Types |
|----------|-------|
| Integer | INT32, INT64 |
| Float | FLOAT32, FLOAT64 |
| Boolean | BOOLEAN |
| String | VARCHAR, BINARY |
| Temporal | DATE, TIME, TIMESTAMP, INTERVAL |
| Complex | MAP (nested objects), LIST (arrays), UNION (mixed types) |
| Special | NULL (unknown until data arrives) |

Types are inferred dynamically. A column's type can change between record
batches. Type coercion rules handle promotions (e.g., INT + FLOAT → FLOAT).

---

## Storage Plugins

### Protocol

Every data source implements a CLOS generic function protocol:

```lisp
(defgeneric scan (plugin source &key columns filter)
  "Return an iterator of record-batches from SOURCE.")

(defgeneric schema (plugin source)
  "Return the schema for SOURCE, or NIL for dynamic discovery.")

(defgeneric list-sources (plugin path)
  "List available tables/files under PATH.")

(defgeneric supports-pushdown-p (plugin operation)
  "Can this plugin push down OPERATION (filter, projection)?")
```

### Planned Plugins

| Plugin | Source | Notes |
|--------|--------|-------|
| **JSON** | `.json` files | Dynamic schema, nested fields, streaming reader |
| **CSV/TSV** | `.csv`, `.tsv` files | Auto-detect delimiter, type inference |
| **Parquet** | `.parquet` files | Columnar, column pruning, row group filtering |
| **In-memory** | Lisp data structures | Lists of plists, hash tables, CLOS objects |
| **PostgreSQL** | Postgres databases | Federated queries (future) |
| **SQLite** | SQLite databases | Federated queries (future) |

### Plugin Registration

Plugins register by name. Queries reference them via schema prefix:

```lisp
;; Direct file reference (auto-detected by extension)
(mpp:query "SELECT * FROM 'data.json'")

;; Explicit plugin reference
(mpp:query "SELECT * FROM fs.\"/data/people.json\"")

;; In-memory data
(mpp:query "SELECT * FROM memory.\"*my-users*\"")
```

---

## SQL Parser

Since SQL is a DSL on top of the s-expression engine, the parser's job is
straightforward: convert SQL text into the same plan nodes that the Lisp DSL
produces.

### Supported SQL (initial)

```sql
SELECT [DISTINCT] columns
FROM source
[JOIN source ON condition]
[WHERE condition]
[GROUP BY columns]
[HAVING condition]
[ORDER BY columns]
[LIMIT n]
```

Plus:
- Subqueries in WHERE and FROM
- Table and column aliases
- Star expansion (`SELECT *`)
- Nested field access (`table.field.subfield`)
- Function calls (`COUNT(*)`, `SUM(col)`, etc.)
- `CASE WHEN ... THEN ... ELSE ... END`
- `CAST(expr AS type)`
- `LIKE`, `IN`, `BETWEEN`, `IS NULL`

### Expression Evaluation

Expressions are evaluated vectorized — operating on entire columns, not
row-by-row. This is critical for performance on columnar data.

---

## Execution Engine

### Operator Model

Operators use the volcano/iterator model. Each operator is a CLOS class with a
`next-batch` method that returns one record-batch or NIL (done).

| Operator | Description |
|----------|-------------|
| `scan` | Read record batches from a storage plugin |
| `filter` | Apply predicate, emit matching rows |
| `project` | Evaluate expressions, produce output columns |
| `hash-aggregate` | GROUP BY with hash-based aggregation |
| `sort` | ORDER BY (external sort for large datasets) |
| `limit` | LIMIT N rows |
| `hash-join` | JOIN via hash table |
| `merge-join` | JOIN via sorted merge |
| `union-all` | Concatenate streams |

### Aggregate Functions

Built-in: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `ARRAY_AGG`.

Extensible — users register custom aggregate functions via CLOS.

---

## Query Optimization

### Cost-Based Optimizer

The optimizer transforms s-expression plans by applying rules:

**Initial optimizations:**
- **Predicate pushdown:** Push WHERE filters into storage plugins
- **Projection pushdown:** Only read requested columns
- **Filter reordering:** Most selective predicates first
- **Constant folding:** Evaluate constant expressions at plan time
- **Limit pushdown:** Push LIMIT into scan when no sort/aggregate

**Future optimizations:**
- Join reordering
- Subquery decorrelation
- Common subexpression elimination

### Logical → Physical Plan

The optimizer converts the logical s-expression plan into a physical execution
plan (tree of operator instances). The conversion chooses implementations
based on cost: hash-join vs merge-join, in-memory sort vs external sort, etc.

---

## Parallel Execution

### Fragments (from Drill)

Drill's key contribution is the fragment model for parallel execution:

- **Major fragment:** A phase of query execution (e.g., scan phase, aggregation
  phase). Separated by exchange operators.
- **Minor fragment:** A parallel slice within a major fragment. One per
  thread/partition. The actual unit of execution.
- **Exchange operator:** Moves data between major fragments.
  - Hash exchange: partition by key (for joins/aggregations)
  - Broadcast exchange: send to all receivers
  - Single exchange: funnel to one receiver (final aggregation)

### Local Parallelism

In monolith mode, the parallelizer creates minor fragments that run in
separate SBCL threads (via `bordeaux-threads`). Data exchange between
fragments uses in-process queues.

### Distributed Parallelism

In distributed mode, minor fragments are assigned to drillbit nodes. Exchange
operators serialize record batches and transfer them over the network.

---

## Distribution (Multi-Node)

### Drillbit Service

Each node runs a drillbit process that:
- Accepts client connections (TCP or HTTP)
- Participates in cluster membership
- Executes assigned minor fragments
- Exchanges data with other drillbits

The drillbit that receives a query becomes the Foreman — it parses, optimizes,
parallelizes, assigns fragments to nodes, and collects results.

### Cluster Membership

Options (in order of implementation):
1. **Static configuration** — list of nodes in a config file (v1)
2. **Custom gossip protocol** — no external dependency
3. **ZooKeeper** — what Drill uses, via socket protocol or CFFI

### Network Transport

- Binary serialization of record batches (Arrow IPC format or custom)
- TCP transport between drillbits
- Connection pooling
- Back-pressure (receiver can slow sender)
- Optional compression for network transfers

---

## Client Interfaces

### 1. Common Lisp Library (primary)

The primary interface. `(ql:quickload :cl-mpp)` and query.

```lisp
(mpp:query "SELECT * FROM 'data.json' WHERE age > 30")
(mpp:query (mpp:scan "data.json") (mpp:filter (> age 30)))
```

### 2. Interactive SQL REPL

Command-line SQL shell for interactive use:
- Formatted table output
- Command history
- Tab completion
- `.tables`, `.schema` metadata commands
- Query timing

### 3. HTTP REST API

For integration with other tools:
- `POST /query` — submit SQL, return JSON results
- `GET /status` — health check
- `GET /profiles` — query profiles
- `GET /storage` — storage plugin configuration

---

## Project Structure

```
cl-mpp/
├── cl-mpp.asd              # ASDF system definition
├── src/
│   ├── api.lisp             # Public API (query, sql, execute, connect)
│   ├── connection.lisp      # Connection/session management
│   ├── plan.lisp            # Plan node definitions
│   ├── dsl.lisp             # Lisp query DSL (macros)
│   ├── data-model.lisp      # Record batches, column vectors
│   ├── types.lisp           # Type system, coercion, schema
│   ├── sql/
│   │   ├── lexer.lisp       # SQL tokenizer
│   │   ├── parser.lisp      # SQL → s-expression plan
│   │   ├── ast.lisp         # AST node definitions
│   │   └── expressions.lisp # Expression evaluator
│   ├── storage/
│   │   ├── protocol.lisp    # Storage plugin CLOS protocol
│   │   ├── registry.lisp    # Plugin registry
│   │   ├── json-plugin.lisp
│   │   ├── csv-plugin.lisp
│   │   ├── parquet-plugin.lisp
│   │   └── memory-plugin.lisp
│   ├── execution/
│   │   ├── operators.lisp   # Relational operators
│   │   ├── aggregates.lisp  # Aggregate functions
│   │   ├── parallelizer.lisp
│   │   ├── exchange.lisp
│   │   └── fragment.lisp
│   ├── planner/
│   │   ├── physical-plan.lisp
│   │   └── optimizer.lisp
│   ├── cluster/
│   │   ├── membership.lisp
│   │   ├── transport.lisp
│   │   └── serialization.lisp
│   ├── service/
│   │   └── drillbit.lisp
│   └── client/
│       ├── repl.lisp
│       └── http-api.lisp
├── tests/
├── docs/
│   └── DESIGN.md            # This document
├── LICENSE
└── README.md
```

---

## Implementation Phases

### Phase 1 — Core Data Model
- Record batches with columnar storage
- Type system with dynamic schema discovery

### Phase 2 — SQL Parser
- Lexer, parser, expression evaluator
- SQL → s-expression plan conversion

### Phase 3 — Storage Plugins
- Plugin CLOS protocol
- JSON, CSV, Parquet, and in-memory plugins
- In-memory plugin: query Lisp data structures directly

### Phase 4 — Execution Engine
- Relational operators (scan, filter, project, aggregate, sort, join, limit)
- Aggregate functions (COUNT, SUM, AVG, MIN, MAX)
- Volcano/iterator model

### Phase 5 — Query Planning
- Logical → physical plan conversion
- Cost-based optimizer (predicate pushdown, projection pushdown)

### Phase 6 — Parallel Execution
- Major/minor fragment model
- Exchange operators (hash, broadcast, single)
- Thread pool for local parallelism

### Phase 7 — Distribution
- Drillbit service
- Cluster membership and discovery
- Inter-node data exchange

### Phase 8 — Client Interfaces & Packaging
- Embedded library mode (DuckDB-style zero-friction)
- Native Lisp query DSL (s-expression plans as primary interface)
- SQL REPL, HTTP API
- Quicklisp/Ultralisp distribution

---

## Dependencies (Likely)

| Library | Purpose |
|---------|---------|
| `cl-json` or `jonathan` | JSON parsing |
| `cl-ppcre` | Regex for SQL LIKE |
| `bordeaux-threads` | Portable threading |
| `usocket` | Network sockets |
| `hunchentoot` or `clack` | HTTP server |
| `cffi` | Parquet/compression FFI (if needed) |

---

## Open Questions

1. **Parquet reader:** Pure CL implementation or CFFI wrapper around
   `arrow-cpp`/`parquet-cpp`? Pure CL is more portable but significant effort.

2. **Arrow compatibility:** Should record batches use Apache Arrow memory
   layout for interop with other tools? Adds complexity but enables zero-copy
   exchange with Arrow-based systems.

3. **JIT compilation:** SBCL can compile Lisp at runtime. Should we JIT-compile
   query expressions into native code for hot paths? This is a major
   performance opportunity unique to CL.

4. **REPL integration:** Should `mpp:query` return results as Lisp data by
   default (lists of plists) or as record batches? Probably Lisp data for the
   library API, record batches for the internal pipeline.

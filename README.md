# cl-mpp

A distributed MPP (Massively Parallel Processing) query engine written in Common Lisp. Inspired by [Apache Drill](https://drill.apache.org/) and [Google's Dremel](http://research.google.com/pubs/pub36632.html).

## What Is This?

cl-mpp is a schema-free SQL query engine that can query structured and semi-structured data (JSON, Parquet, CSV, and more) without requiring upfront schema definitions or a centralized metadata repository. It discovers schema dynamically at query time.

## Design Principles

- **Schema-free:** No DDL required. Point at data and query it.
- **Dynamic schema discovery:** Schema is inferred from the data itself at query time.
- **Distributed execution:** Queries are parallelized across multiple nodes.
- **Extensible storage plugins:** Add new data sources without modifying the core engine.
- **Common Lisp native:** SBCL for performance, CLOS for extensibility, conditions for error handling.

## Architecture

```
                    ┌─────────────┐
                    │   Client    │
                    │  (SQL/REPL) │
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
| **Foreman** | Drillbit (foreman role) | Receives queries, coordinates execution |
| **SQL Parser** | Calcite parser | SQL → logical plan (AST) |
| **Optimizer** | Cost-based optimizer | Reorders operators for optimal execution |
| **Parallelizer** | Parallelizer | Splits physical plan into major/minor fragments |
| **Execution Engine** | Fragment executor | Runs operator pipelines in parallel threads |
| **Storage Plugins** | Storage plugins | Extensible data source adapters |
| **Exchange Operators** | Exchange (sender/receiver) | Move data between fragments across nodes |

## Storage Plugins (Planned)

- **Filesystem:** JSON, CSV, TSV, Parquet files (local + S3)
- **Databases:** PostgreSQL, SQLite (federated queries)
- **In-memory:** Query Lisp data structures directly

## Status

Early development. See [Issues](https://github.com/soniccyclops-bot-collab/cl-mpp/issues) for the roadmap.

## Reference

- [Apache Drill Architecture](https://drill.apache.org/docs/architecture-introduction/)
- [Apache Drill Query Execution](https://drill.apache.org/docs/drill-query-execution/)
- [Google Dremel Paper](http://research.google.com/pubs/pub36632.html)

## License

MIT

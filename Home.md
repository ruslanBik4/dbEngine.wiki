# dbEngine documentation

dbEngine is a schema-aware database toolkit for Go: a checked SQL builder and a
typed code generator for PostgreSQL, MySQL/MariaDB, SQLite and Oracle, and
declarative migrations from DDL files for PostgreSQL.

| Guide                                 |                                                                                            |
|---------------------------------------|--------------------------------------------------------------------------------------------|
| [Getting started](Getting-Started) | install, describe a table, open the database, first queries                                |
| [Databases](Databases)             | PostgreSQL, MySQL/MariaDB, SQLite, Oracle: URLs, dialects, Go types, limits                |
| [Migrations](Migrations)           | the `cfg/DB` folder and exactly what is changed automatically                              |
| [Query builder](Query-Builder)     | options, `Where` operators, argument types, raw SQL, errors                                |
| [Code generation](Code-Generation) | `cmd/generate_db` and the generated API                                                    |
| [Other languages](Other-Languages) | generated C# (Dapper), Rust (sqlx), Kotlin (Exposed), C++ (SOCI) and Python (DB-API) code  |
| [From a design](From-a-Design)     | DBML, Mermaid erDiagram, Prisma, D2 → `CREATE TABLE` DDL for each database                 |
| [Paid codegen API](Paid-Codegen-API)   | `codegenapi` + `x402pay`: the generators as an x402 pay-per-call HTTP API, deploy, listing |
| [Configuration](Configuration)     | `CfgDB`, connection options, environment variables                                         |
| [Importing data](Importing-Data)   | CSV `COPY`, bulk copy, Excel workbooks                                                     |
| [Troubleshooting](Troubleshooting) | common errors and log messages                                                             |

Runnable programs are in [examples](https://github.com/ruslanBik4/dbEngine/tree/master/examples/), and the API reference is on
[pkg.go.dev](https://pkg.go.dev/github.com/ruslanBik4/dbEngine/dbEngine).

---
_This page is generated from [docs/README.md](https://github.com/ruslanBik4/dbEngine/blob/master/docs/README.md). Edit it there._

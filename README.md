<!--lint disable awesome-git-repo-age-->
# Awesome DuckDB [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) <!-- omit in toc -->

> A curated list of awesome DuckDB libraries, tools and resources.

[DuckDB](https://duckdb.org/) is an analytical in-process SQL database management system.

DuckDB 2.0.0 was released on 2026-10-21: see the [announcement blog post](https://duckdb.org/2026/10/21/announcing-duckdb-200).

<!-- omit in toc -->
## Contents

- [Resources](#resources)
- [Installers](#installers)
- [Newsletters](#newsletters)
- [Logos and Icons](#logos-and-icons)
- [Client APIs](#client-apis)
- [Tools Powered by DuckDB](#tools-powered-by-duckdb)
- [Backends](#backends)
- [Libraries Powered by DuckDB](#libraries-powered-by-duckdb)
- [DuckDB Clients and UIs](#duckdb-clients-and-uis)
  - [Web Clients (WebAssembly)](#web-clients-webassembly)
- [SQL Clients and IDE that Support DuckDB](#sql-clients-and-ide-that-support-duckdb)
- [Projects Powered by DuckDB](#projects-powered-by-duckdb)
- [Integrations](#integrations)
- [Client-Server Setups](#client-server-setups)
- [Extensions](#extensions)
  - [Core Extensions](#core-extensions)
  - [Community Extensions](#community-extensions)
  - [Other Extensions](#other-extensions)
  - [Extension Statistics](#extension-statistics)
- [Tutorials](#tutorials)
- [Media](#media)
  - [Talks](#talks)
  - [Podcasts](#podcasts)
  - [Blog Posts](#blog-posts)
  - [Books](#books)
- [Contribute](#contribute)

## Resources

- [Official documentation](https://duckdb.org/docs/) - Official DuckDB documentation.
  - [Official blog](https://duckdb.org/news/) - Official DuckDB blog.
  - [DuckDB RSS feed](https://duckdb.org/feed.xml) - Feed for the official DuckDB blog.
  - [DuckDB clients](https://duckdb.org/docs/clients/overview) - Client APIs for DuckDB.
  - [DuckDB documentation PDF](https://blobs.duckdb.org/docs/duckdb-docs.pdf) - The DuckDB documentation as a single PDF file.
  - [DuckDB documentation MD](https://blobs.duckdb.org/docs/duckdb-docs.md) - The DuckDB documentation as a single Markdown file.
- [DuckLake](https://ducklake.select/) - A lakehouse format from the team behind DuckDB.
- [duckdb-docker](https://github.com/duckdb/duckdb-docker) - Official Docker image for the DuckDB CLI.
- [DuckDB setup](https://github.com/marketplace/actions/duckdb-setup) - GitHub Action to install DuckDB in CI.
- [Serverless DuckDB over S3](https://github.com/BauplanLabs/quack-reduce/) - Running DuckDB over a data lake on S3 using lambda.
- [DuckDB snippets](https://duckdbsnippets.com/) - Collection of snippets curated by MotherDuck.
- [DuckDB tldr page](https://tldr.inbrowser.app/pages/common/duckdb) - DuckDB's entry in [tldr pages](https://tldr.sh/), available in CLI via the `tldr duckdb` command.
- [DuckDB AWS Lambda layer (Node.js)](https://github.com/tobilg/duckdb-nodejs-layer) - Run DuckDB in AWS Lambda functions.
- [DuckDB AWS Lambda layer (Python)](https://github.com/bengeois/aws-layer-duckdb-python) - Run DuckDB in AWS Lambda functions using Python.
- [Serverless DuckDB as API](https://github.com/tobilg/serverless-duckdb) - Use DuckDB as API with Amazon API Gateway and AWS Lambda.
- [Serverless Parquet Repartitioner](https://github.com/tobilg/serverless-parquet-repartitioner) - Use DuckDB to repartition data in S3-based Data Lakes.
- [Observable notebooks](https://observablehq.com/search?query=duckdb&sort=created&direction=desc&useES=true) - Notebooks using DuckDB on the Observable data visualization platform.
- [duckdb-nf](https://github.com/edmundmiller/duckdb-nf) - Example uses of DuckDB with Nextflow.
- [DuckERD CLI](https://github.com/tobilg/duckerd) – A CLI tool to create an ER Diagram from DuckDB database files.
- [SQLNotebook](https://www.timestored.com/sqlnotebook/) - SQL notebooks by TimerStored powered by DuckDB.
- [DuckDB execution plan visualizer](https://github.com/DBatUTuebingen/duckdb-explain-visualizer) - Visualizing and understanding DuckDB EXPLAIN plans made easy.
- [Awesome DuckLake](https://github.com/esadek/awesome-ducklake) - A curated list of awesome DuckLake tools and resources.
- [DuckDB in Science](https://duckdb.org/science/) - A collection of scientific papers building on DuckDB.
- [Prepare.sh DuckDB sandbox](https://prepare.sh/workspaces/duckdb) - Free browser-based sandbox on a dedicated cloud VM with DuckDB 2.0 or 1.5 and 200,000 sample rows as Parquet, CSV and JSON for comparing formats.

## Installers

- [Official installation page](https://duckdb.org/docs/installation/)
- [Brew formula](https://formulae.brew.sh/formula/duckdb)
- Third-party installation options. Note: these are not maintained by the core DuckDB team – proceed with caution.
    - [DuckDB version manager (`duckman`)](https://github.com/NiclasHaderer/duckdb-version-manager) – Cross-platform installer and version manager for DuckDB.
    - [Snap package](https://github.com/habedi/duckdb-snap) - Snap package of DuckDB, e.g., for Ubuntu Linux.
    - [Chocolatey packages](https://community.chocolatey.org/packages/duckdb) - Chocolatey package for Windows.

## Newsletters

- [DuckDB Newsletter](https://motherduck.com/duckdb-news/) - Monthly newsletter by MotherDuck.
- [Learn DuckDB by example](https://learningduckdb.com/) - Newsletter by Tobias Müller.

## Logos and Icons

- [Logos](https://duckdb.org/faq#where-do-i-find-the-duckdb-logo) - DuckDB logos.
- [Iconify](https://icon-sets.iconify.design/simple-icons/duckdb/) - Monochrome DuckDB icon in Iconify.

## Client APIs

- [C](https://duckdb.org/docs/clients/c/overview)
- [C++](https://duckdb.org/docs/clients/cpp)
- [CLI](https://duckdb.org/docs/clients/cli/overview)
- [Go](https://github.com/duckdb/duckdb-go)
- [Haskell](https://github.com/Tritlo/duckdb-haskell)
- [Julia](https://duckdb.org/docs/stable/clients/tertiary_clients/julia)
- [Node.js](https://duckdb.org/docs/stable/clients/node_neo/overview)
- [Python](https://duckdb.org/docs/clients/python/overview)
- [R](https://duckdb.org/docs/clients/r)
- [Ruby](https://github.com/suketa/ruby-duckdb)
- [Rust](https://github.com/duckdb/duckdb-rs)
- [Swift](https://duckdb.org/docs/stable/clients/tertiary_clients/swift)
- [WebAssembly (Wasm)](https://duckdb.org/docs/clients/wasm/overview)
- [ADBC](https://duckdb.org/docs/clients/adbc)
- [ODBC](https://duckdb.org/docs/clients/odbc/overview)
- [.NET](https://github.com/Giorgi/DuckDB.NET/)
- [Common Lisp](https://github.com/ak-coram/cl-duckdb)
- [PowerShell](https://github.com/dfinke/PSDuckDB)
- [Dart](https://github.com/TigerEyeLabs/duckdb-dart)
- [PHP](https://github.com/satur-io/duckdb-php)
- [PHP (PDO)](https://github.com/thomas-0816/pdo-duckdb-php)
- [PHP (native extension)](https://github.com/martin-juul/php-duckdb) - Native PHP extension for DuckDB with a typed API, streaming results, and asynchronous queries.
- [PHP (Quack Remote Protocol)](https://github.com/thomas-0816/duckdb-quack-protocol-php)
- [Zig](https://github.com/guanchzhou/zig-duckdb) - Zig 0.17+ bindings for DuckDB 2.0+ with zero-copy columnar vectors, typed struct projection, a DataChunk appender, and SQL sandboxing.

## Tools Powered by DuckDB

### Business Intelligence & Dashboards

#### Commercial

- [Definite](https://www.definite.app/) - Definite pulls all your data into a single place for analytics and dashboards. No engineering or SQL required. Get a managed data warehouse (DuckDB), ELT, data modeling / transformations and BI in a single platform. ([pricing](https://www.definite.app/pricing))
- [Basedash](https://www.basedash.com) - AI-native business intelligence platform that turns plain-English questions into SQL, charts and dashboards. Its managed warehouse runs on DuckDB, and MotherDuck can be connected as a data source. ([pricing](https://www.basedash.com/pricing))
- [reeqee](https://reeqee.de) - Ask questions about Excel, CSV and XRechnung files in German and see the SQL behind each result, executed in the browser with DuckDB-Wasm.
- [ATX AnalyticsTable](https://atxinstitute.com/products/analyticstable) - Interactive data table and dashboard tool powered by DuckDB for fast local SQL analytics and AI assistant-guided exploration. ([pricing](https://atxinstitute.com/products/analyticstable/pricing))
- [Databrain](https://www.usedatabrain.com/) - Embedded dashboards for SaaS applications. Uses DuckDB to query CSV files and Amazon S3 data. ([pricing](https://www.usedatabrain.com/pricing))

#### Open Core (Free & Open Source + Optional Paid/Hosted Tier)

- [Evidence](https://evidence.dev) - Generate reports using SQL and markdown. The DuckDB connector allows querying across DuckDB, CSV, Parquet and JSON. ([Evidence Cloud](https://evidence.studio/pricing))
- [Rill Data](https://github.com/rilldata/rill) - Tool for effortlessly transforming data sets into powerful, opinionated dashboards using SQL. ([Rill Cloud](https://www.rilldata.com/pricing))
- [Shaper](https://github.com/taleshape-com/shaper) - Open-source SQL-driven data dashboards, powering Taleshape, built on DuckDB. ([managed hosting](https://taleshape.com/plans-and-pricing))

#### Free & Open Source

- [Pondview](https://github.com/paulmupeters/pondview-bi) - Open-source, DuckDB-powered BI workspace for AI-assisted analysis, SQL, charts, and dashboards.
- [DUX](https://github.com/wikar/dux) - Self-hosted analytics stack with a semantic model, DAX-inspired queries compiled to DuckDB SQL, DuckLake storage and dashboards.
- [CloudBridge](https://github.com/JetSquirrel/cloudbridge) - Open-source desktop app for analyzing cloud and AI costs, with a local DuckDB ledger, spending dashboards, and configurable alerts.
- [VetroBI](https://github.com/ludoviciphilip/VetroBI) - Open-source (0BSD) desktop BI app for Linux and Windows that opens Power BI `.pbip`/`.pbix` projects; uses embedded DuckDB to ingest Excel, CSV, Parquet, JSON, REST APIs and databases, with a native Rust DAX engine and a visual Power Query editor.

#### Free (Proprietary / Source-Available)

- [Excellent Bi](https://trobee.one/ebi/) - Duck Powered simple analysis and business intelligence dashboard.  Load excel, csv, parquet files, instantly query your data in the query analyzer tool, make multiple simple dashboards.  Data stays local in OPFS local browser storage which is native to Edge and Chrome. (proprietary; free to use)
- [ReportBurster](https://github.com/flowkraft/reportburster) - Business Intelligence Done Right - ReportBurster uses DuckDB as its in-process analytics database engine, and for larger workloads, supports ClickHouse too. (SSPL v1, source-available)

### Data Exploration & Visualization

#### Commercial

- [SelfSync](https://selfsync.c100k.eu) - Build a DuckDB database with all the activities (i.e. FIT files) contained in a Garmin data export for local analysis with any compatible client or AI assistants.

#### Open Core (Free & Open Source + Optional Paid/Hosted Tier)

- [Enso Analytics](https://www.ensoanalytics.com/) - Dual visual/textual programming language and analytics platform, allowing DuckDB to be used as a data engine for its visual analytics and low-code workflows. ([Enso Cloud](https://www.ensoanalytics.com/pricing))
- [Latitude](https://latitude.so) - Latitude uses DuckDB to power data snapshots. Drop a CSV file and query it with SQL at the speed of light. ([paid cloud](https://latitude.so/pricing))
- [Kavla](https://github.com/aleda145/kavla) - Infinite canvas for exploratory data analysis. Real time collaboration in the cloud version [kavla.dev](https://kavla.dev)
- [LightlyStudio](https://github.com/lightly-ai/lightly-studio) - Computer vision dataset explorer that uses a local DuckDB file as its default database. ([LightlyStudio Enterprise](https://docs.lightly.ai/studio/enterprise/))
- [frds](https://frds.io/) - Desktop research workspace with DuckDB compiled in. Query and join Stata, SAS and SPSS files alongside Parquet, Excel and CSV in a single SQL statement, then trace tables in a paper back to the scripts and data that produced them.

#### Free & Open Source

- [Apple Embedding Atlas](https://apple.github.io/embedding-atlas/) - A tool that provides interactive visualizations for large embeddings. Uses DuckDB.
- [Cloudspecs](https://cloudspecs.fyi/) - Live visualization tool that enables cloud system architects to answer specific instance selection questions, powered by DuckDB-Wasm.
- [Dex](https://github.com/exmergo/dex) - Agent skills for profiling DuckDB databases, verifying joins, and mapping schemas through a read-only engine, with a seeded local DuckDB demo.
- [Chaski](https://github.com/ubica-ecuador/chaski) - Grafana data source app that runs DuckDB-Wasm in the browser: a dashboard loads its data once, then its panels filter, group and join it locally, with Mosaic linked views.
- [Sive Desktop](https://github.com/antvis/Sive) - Desktop app that uses DuckDB to join data from files and databases locally. Users can ask questions in natural language, inspect the generated SQL, and visualize the results.
- [IceGraph](https://github.com/YanivZalach/IceGraph) - Read-only Apache Iceberg debugger that shows table metadata, snapshots, manifests, and data and delete files as an interactive graph. It can read tables through a DuckDB server over the Quack protocol, as well as through Spark Connect or PyIceberg.
- [Corbase](https://github.com/apogex/corbase) - Local-first desktop app for Apple Health recovery, sleep, and endurance analytics powered by an embedded DuckDB database (macOS and Linux).
- [Alephgrid](https://github.com/alephgrid/alephgrid) - Self-hosted spreadsheet that keeps each workbook in one DuckDB file, so the grid can scroll, filter and summarize tens of millions of rows. Reads CSV, Parquet, Arrow, JSON and XLSX files, runs SQL, and has an MCP server for AI agents.

#### Free (Proprietary / Source-Available)

- [Cosmograph](https://cosmograph.app/) - Beautiful visualization and analytics right in the browser. (proprietary app with a free non-commercial tier; its cosmos.gl library is open source)
- [Datakit](https://datakit.page/) - The privacy-first data analysis toolkit. (proprietary; free tier)
- [OpenSheet](https://opensheet.app) - Spreadsheet-style data tool with visual canvas, inline editing, and AI commands for SQL transformations. (proprietary; free to use)
- [Unwrap](https://unwrap.tools/) - Opens unfamiliar CSV, JSON, Excel and ZIP exports in the browser and profiles them locally in an in-memory DuckDB workspace (WebAssembly); file contents are never uploaded. (proprietary; free to use)
- [Alginte](https://www.alginte.com) - Self-hosted Kafka console whose SQL page runs DuckDB to query Kafka topics and Kafka Streams state stores, and join them with CSV, Parquet or JSON files. (proprietary; free Community edition)

### ETL, Pipelines & Orchestration

#### Commercial

- [Bauplan](https://www.bauplanlabs.com/) - A serverless data transformation platform for data lakes. ([pricing](https://www.bauplanlabs.com/pricing))

#### Open Core (Free & Open Source + Optional Paid/Hosted Tier)

- [SQLMesh](https://github.com/TobikoData/sqlmesh) - A next-generation data transformation and modeling framework with support for DuckDB connections for state, transformations & running unit tests locally. ([Tobiko Cloud](https://tobikodata.com))
- [DBTrail](https://github.com/dbtrail/dbtrail) - Analytical replica for MySQL: follows the binlog like a replica and keeps the tables as Parquet snapshots in a folder or S3 bucket, with a generated `views.sql` so DuckDB queries them as tables. Also answers the same SQL on a MySQL-protocol port backed by DuckDB, and keeps every version of every row. ([dbtrail.com](https://dbtrail.com))

#### Free & Open Source

- [AnkaFlow](https://github.com/targetta/ankaflow) - YAML-based data pipeline framework that runs both locally and fully in-browser designed for data engineers, ML teams, and SaaS developers who need flexible, SQL-powered pipelines.
- [DatalakeStudio](https://github.com/javitorres/datalakeStudio) - Load, explore, transform your datasets and expose them via API. Integration with external APIs, S3, PostgreSQL and ChatGPT.
- [Duckle](https://github.com/SouravRoy-ETL/duckle) - Local-first visual ETL/ELT studio. Drag sources, transforms and sinks onto a canvas; it compiles to plain DuckDB SQL and runs entirely on DuckDB. Open source desktop app, with a built-in MCP server for generating and running pipelines from natural language.
- [ETLX](https://github.com/realdatadriven/etlx) - DuckDB-powered ETL tool written in Go, inspired by evidence.dev's syntax. It uses a structured Markdown config where heading levels define nested blocks, yaml code blocks specify metadata, and sql code blocks handle data interactions. Enables clean, code-light orchestration with minimal setup.
- [yato](https://github.com/Bl3f/yato) - The smallest DuckDB SQL orchestrator on Earth.
- [Renart](https://getrenart.com/) - Local-first open source data platform for SQL and Python pipelines, notebooks and dashboards, with DuckDB support and declarative workflow definitions in Git.
- [Ternlux](https://github.com/Ternlux/ternlux) - Open-source desktop app for ETL and data analysis. Joins databases, files and APIs in one step, running the join locally in DuckDB or pushing it down to the source database. An AI assistant drafts the plan and SQL for review before anything runs, using your own API key or a local model.
- [OndatraSQL](https://github.com/ondatra-labs/ondatrasql) - Data pipeline runtime in a single binary: SQL models run on DuckDB, with DuckLake as the catalog for snapshots, change detection and time travel. API ingestion is written in Starlark and can be recorded and replayed offline for tests. (AGPL-3.0)
- [stripe-to-aws-s3-iceberg](https://github.com/InflexTrace/stripe-to-aws-s3-iceberg) - Syncs Stripe subscriptions into Apache Iceberg tables on Amazon S3 Tables. AWS Lambda functions use DuckDB's `iceberg` extension to upsert with `MERGE INTO`.
- [Duckpad](https://github.com/hugues31/duckpad) - Self-hosted web app for building data pipelines on a canvas, where each step is a DuckDB SQL query or a Python class working on DuckDB relations. Shows the result of every step, traces a result cell back to the source rows behind it, and versions projects as Git repositories.
- [DE Arsenal](https://github.com/KooEric/de-arsenal) - YAML data pipelines on one machine that ingest files, APIs and databases into Parquet and transform them with DuckDB. (Apache-2.0)
- [PhotonData](https://github.com/photon-research/photondata) - Python toolkit for collecting and normalizing historical market data. Stores bars in local Parquet files and uses DuckDB to query the store and check data coverage.
- [polygon-flatfiles](https://github.com/gvdb-dev/polygon-flatfiles) - Python tool that converts Polygon.io (Massive) flat files into daily Parquet files. Stock trades and quotes are converted with DuckDB; options trades with PyArrow. (Apache-2.0)

#### Free (Proprietary / Source-Available)

- [Amphi ETL](https://github.com/amphi-ai/amphi-etl) - Low-code data pipelines for structured and unstructured data. SQL transformations are powered by DuckDB. (Elastic License 2.0, source-available)

### Query Engines, Federation & Warehouses

#### Commercial

- [Boiling Data](https://boilingdata.com/) - Serverless data analytics overlay on top of S3 Data Lakes. ([pricing](https://www.boilingdata.com/))
- [DBConvert Streams](https://streams.dbconvert.com/) - Database IDE and migration tool with DuckDB-powered federated SQL. ([pricing](https://streams.dbconvert.com/pricing))
- [Greybeam](https://www.greybeam.ai/) - Routes your Snowflake queries to a DuckDB powered warehouse to reduce costs and speed up queries. ([pricing](https://www.greybeam.ai/pricing))
- [Varan](https://varan.cloud) - Desktop SQL client that runs one query across PostgreSQL, MySQL, DuckDB and CSV/Excel files, allowing multi-source JOINs and data versioning powered by a local-first DuckDB engine. ([pricing](https://varan.cloud/pricing))
- [Altertable](https://altertable.ai/) - A DuckDB-powered context lakehouse combining real-time ingestion, federated SQL, and governed data access for analytics, applications, and AI agents. ([pricing](https://altertable.ai/pricing))
- [Thunderduck](https://thunderduck.ai/) - Managed or self-hosted data warehouse built on DuckDB. It federates Postgres, MySQL, BigQuery, Iceberg and Parquet/CSV/Excel sources without copying data, and runs every query in its own isolated, right-sized engine. ([pricing](https://thunderduck.ai/pricing))
- [Databasin](https://www.databasin.ai/) - Data and AI platform built around an Apache Iceberg lakehouse. DuckDB is one of its native SQL engines, next to Trino and a Spark-compatible engine, and runs read-only, single-node queries on the same lakehouse tables for small-to-medium data and quick prototyping. ([docs](https://www.databasin.ai/docs/lakehouse/multi-engine/))

#### Open Core (Free & Open Source + Optional Paid/Hosted Tier)

- [Arc](https://github.com/Basekick-Labs/arc) - Time-series data warehouse built on DuckDB. ([commercial license](https://github.com/Basekick-Labs/arc))
- [Spice.ai](https://github.com/spiceai/spiceai) - A unified SQL query interface and portable runtime to locally materialize (using an embedded DuckDB), accelerate, and query datasets from any database, data warehouse, or data lake. ([Spice.ai Cloud](https://spice.ai))

#### Free & Open Source

- [DataSpoc Lens](https://github.com/dataspoclab/dataspoc-lens) - Virtual warehouse over cloud Parquet. SQL shell, Jupyter/Marimo notebooks, AI natural language queries, and local cache — all powered by DuckDB.
- [Hugr](https://hugr-lab.github.io/) - An data mesh platform and high-performance GraphQL backend powered by DuckDB.
- [UniverSQL](https://github.com/buremba/universql) - An implementation of Snowflake API, enables running queries on Snowflake tables locally with DuckDB without a running warehouse.
- [crossql](https://github.com/hamarshehmhmd/crossql) - CLI that attaches Postgres, MySQL, SQLite and DuckDB databases plus CSV/Parquet/JSON files to DuckDB read-only, so one SQL query can join across them, and snapshots named queries into a SQLite/DuckDB file or Parquet folder for BI tools. (AGPL-3.0)
- [Igloo](https://github.com/akkio-inc/Igloo) - SQL data warehouse that runs queries on an embedded DuckDB over Apache Iceberg tables in your own object storage. Speaks the PostgreSQL wire protocol and runs SQL written for Snowflake.

#### Free (Proprietary / Source-Available)

- [Boilstream](https://boilstream.com/) - Manage with SQL, like for creating topics (tables) and derived topics (materialised views) - all landing on object storage in DuckLake as optimised Parquet files. (proprietary core shipped as binaries, free-forever community tier; SDKs are open source)

### Data APIs, Integration & AI Access

#### Commercial

- [Bonnard](https://bonnard.ai) - Business intelligence through MCP-compatible AI clients, with charts and dashboards over connected databases, including DuckDB on MotherDuck. ([pricing](https://bonnard.ai/pricing))
- [Census](https://www.getcensus.com/) - Census's dataset diffing for incremental syncs is powered by DuckDB. ([pricing](https://www.fivetran.com/pricing) — Census was acquired by Fivetran)
- [Offloader](https://offloader.dryga.com/) - Uses DuckDB to serve REST endpoints from published Parquet snapshots with tenant-scoped access and configured filters (BSL 1.1).

#### Free & Open Source

- [VulcanSQL](https://vulcansql.com/) - DuckDB can be used as a caching layer or a data connector in VulcanSQL, a Data API framework for data folks to create REST APIs by writing SQL templates.
- [CNEquity](https://github.com/rootSunc/CNEquity) - Self-hosted China A-share market data lake; DuckDB views over its Parquet datasets back SQL queries from the CLI and a read-only `run_sql` tool in its MCP server for AI agents.
- [PocketDuck](https://github.com/mailbus/PocketDuck) - Single-binary backend pairing PocketBase (auth, files, realtime) with an embedded DuckDB runtime: read-only analytics API, cross-source joins over Parquet/CSV/SQLite/PostgreSQL/MySQL, and exports to Parquet, PostgreSQL and Excel.
- [duckdb-vectors](https://github.com/bernard357/duckdb-vectors) - MCP or embeddable semantic-search building block for agentic systems — hybrid vector + exact-token search over a local DuckDB file, no external vector database.
- [schemagate](https://github.com/ashishsinha1602/schemagate) - Python library and MCP server for text-to-SQL agents that gives the model only the tables a question needs and the caller may read. Reflects a DuckDB file through duckdb-engine.
- [sqrail](https://github.com/yhay81/sqrail) - Single-binary C++20 CLI around embedded DuckDB that runs one read-only SQL query over explicitly bound CSV, TSV, JSON, JSONL, and Parquet files with resource limits, streaming JSONL or atomic file output, and a 195-word contract for coding agents. MIT.
- [fons](https://github.com/KooEric/fons) - Single Go binary with DuckDB embedded that registers files and databases as sources and joins them in one SQL query, with a read-only MCP server for AI agents. (Apache-2.0)
- [allratestoday-dlt](https://github.com/AllRates-Today/allratestoday-dlt) - dlt pipeline that loads official central bank tables and market exchange rates from the AllRatesToday API into a DuckDB file. Requires an API key. (MIT)
- [pseudogate](https://github.com/zichengalexzhao/pseudogate) - MCP server that sits between an AI agent and DuckDB (also Postgres and BigQuery): opens a DuckDB file read-only, allows one read-only SELECT at a time and returns personal columns as stable tokens computed in the database. (Apache-2.0)

### Product, Web & Application Analytics

#### Open Core (Free & Open Source + Optional Paid/Hosted Tier)

- [HitKeep](https://github.com/PascaleBeier/hitkeep) - Open-source, privacy-first web analytics for traffic, funnels, ecommerce, Search Console, and AI visibility. Runs as a single Go binary with embedded DuckDB. ([HitKeep Cloud](https://hitkeep.com/cloud))
- [Virling](https://github.com/virling/virling) - Open-source web analytics that credits each payment (Stripe, Paddle, Polar, Dodo Payments and others) to the visit and channel that brought it. Single Rust binary with embedded DuckDB. ([hosted](https://virling.com/pricing))

#### Free & Open Source

- [Phoenix Analytics](https://github.com/lalabuy948/PhoenixAnalytics) - Plug and play analytics for Phoenix applications, powered by DuckDB.
- [stratif.io](https://stratif.io) - Open-source, self-hosted, warehouse-native product analytics. Runs funnels, retention, and paths on DuckDB (and Postgres, Snowflake, ClickHouse, Databricks).

### Geospatial

#### Commercial

- [Honeycomb Maps](https://www.honeycombmaps.com/) - A browser-based geospatial analysis tool leveraging DuckDB-Wasm. ([pricing](https://www.honeycombmaps.com/pricing))

#### Free & Open Source

- [Kepler.gl](https://kepler.gl/) - Kepler.gl is a powerful open-source geospatial analysis tool for large-scale data sets, now embeds duckdb wasm to create geospatial layers.
- [Whereabouts](https://github.com/ajl2718/whereabouts) - Fast, accurate, open-source geocoding in Python, using DuckDB.
- [duck soup](https://github.com/henrik716/duck-soup) - Config-driven geospatial ETL: a YAML pipeline (or visual web editor) of sources, spatial/attribute joins, geoprocessing and field mapping compiles to a chain of DuckDB spatial SQL views and writes GeoPackage or GeoParquet. Reads GeoJSON, Shapefile, FileGDB, WFS, OGC API Features, ArcGIS REST, Parquet, PostgreSQL and more.
- [open-business-finder](https://github.com/Pinlyx/open-business-finder) - Command-line tool that queries Overture Maps places in place with DuckDB to list local businesses by country, region, district and category, with no API key.
- [Pacha](https://github.com/ubica-ecuador/pacha) - Docker Compose stack for spatio-temporal Grafana dashboards, with DuckDB and its spatial extension as a server-side Grafana data source and DuckDB-Wasm in the browser, kepler.gl map panels and TiTiler for GeoParquet, COG and Zarr. ([live gallery](https://pacha.ubica.dev))

### Observability, Logs & Security

#### Open Core (Free & Open Source + Optional Paid/Hosted Tier)

- [Tailpipe](https://github.com/turbot/tailpipe) - An open-source SIEM for instant log insights. ([commercial license](https://turbot.com/open-source))

#### Free & Open Source

- [Sloggo](https://github.com/phare/sloggo) - Minimal RFC 5424 syslog collector and viewer based on DuckDB. Runs as a single, resource-friendly process.
- [Fanout](https://github.com/labstack/fanout) - Self-hosted OpenTelemetry backend that stores traces, logs and metrics as Parquet and queries them with embedded DuckDB. Runs as a single binary.
- [sigmaduck](https://github.com/amandykovxd/sigmaduck) - Compiles Sigma detection rules to DuckDB SQL and runs them over JSONL and Parquet log files for batch threat hunting.

### Data Quality & Governance

#### Commercial

- [CAT by justcat.it](https://justcat.it) - Data quality toolkit for data teams: shared tests for databases, BI models and files, run from a desktop app, the command line or a pipeline. Tests DuckDB databases, and loads Excel and CSV files into in-memory DuckDB so their tests are written in DuckDB SQL. ([plans](https://docs.justcat.it/compare-plans/))

#### Free & Open Source

- [DataCharter](https://github.com/datacharter/datacharter) - Local, contract-governed data explorer. Federates files and databases (Postgres, Snowflake, BigQuery, Excel, and more) through DuckDB — SQL editor, charts, profiling — then hands AI agents a PII-masked, read-only query surface over MCP. Apache-2.0.
- [DataOps TestGen](https://github.com/DataKitchen/dataops-testgen) - Open-source data quality tool that profiles tables and generates and runs data quality tests; connects to DuckDB databases and uses DuckDB to profile and test CSV, Parquet, and JSON files locally, in Amazon S3, or in Azure Blob Storage. Apache 2.0.
- [Data Contract CLI](https://cli.datacontract.com) - Command-line tool to test data against data contracts in the Open Data Contract Standard (ODCS). Converts from and to formats such as SQL DDL, dbt, Avro, and JSON Schema. Uses DuckDB to run schema and quality checks on sources such as CSV, Parquet and JSON files (local, S3, GCS, Azure), DuckDB databases, Iceberg tables and Kafka topics. MIT.
- [sqlwhy](https://github.com/yyzquwu/sqlwhy) - DuckDB CLI that traces missing or duplicated keys through joins and filters and compares saved query results by key. MIT.
- [DataRanger](https://github.com/akshaysharma1088/dataranger) - Finds data-quality incidents in a DuckDB table or exported files and repairs only those it can prove against the source's control totals. Uses DuckDB as its local engine. MIT.

#### Free (Proprietary / Source-Available)

- [DQOps](https://dqops.com) - Data quality platform for data engineers, data quality teams and data operations. (Business Source License 1.1, source-available)
- [DataSimula Fixture Studio](https://datasimula.com/fixture-studio/) - Browser-based synthetic fixture generator powered by DuckDB-Wasm and Pyodide. Imports SQL DDL or OpenAPI schemas and exports repeatable multi-table test datasets as DuckDB, Parquet, SQLite, CSV, or JSON locally without uploading data. (proprietary; free to use)

### File Viewers & Pivot Tables

#### Free & Open Source

- [ADPivot](https://github.com/danilo-css/analytics-data-pivot) - No code tool built on top of DuckDB-Wasm and Pyodide that helps build pivot tables from databases of any size with a few clicks.
- [duckdb.yazi](https://github.com/wylie102/duckdb.yazi) - Preview csv/tsv, json, and Parquet files in the yazi file manager using duckdb. View the raw data, or a "summarized" view with data-types, min, max, avg etc. for all columns.
- [Huey](https://github.com/rpbouman/huey) - Blazing-fast & intuitive pivot tables on Parquet, CSV, JSON files and DuckDB tables in the browser based on DuckDB-Wasm. open-source (MIT). Zero install!
- [Parquet Explorer](https://marketplace.visualstudio.com/items?itemName=AdamViola.parquet-explorer) - Visual Studio Code extension for exploring Parquet files with SQL, powered by DuckDB.
- [Folio](https://github.com/jakubro/folio) - Serves a folder of markdown and data files as browser pages, using DuckDB to open CSV, JSON Lines, Parquet and DuckDB files as sortable tables and to run SQL written in the documents. GPL-3.0.
- [Bamboo](https://github.com/OldPanda/bamboo) - Desktop viewer for local Parquet, CSV and TSV files and Parquet on Amazon S3 and Cloudflare R2, with read-only DuckDB SQL, column profiling and pivot tables.

### Notebooks & Embedded Engines

#### Free (Proprietary / Source-Available)

- [SpurLab](https://getspur.dev/spurlab) - Desktop Jupyter notebook for agent-driven data exploration that runs Python, SQL, and DuckDB cells against an embedded local DuckDB. (no published license; free to use)

#### Commercial

- [Hex Dataframe SQL](https://learn.hex.tech/docs/explore-data/cells/sql-cells/sql-cells-introduction) - Hex's Dataframe SQL cells are powered by DuckDB. ([pricing](https://hex.tech/pricing))
- [Mode](https://mode.com/blog/how-we-switched-in-memory-data-engine-to-duck-db-to-boost-visual-data-exploration-speed/) - Mode uses DuckDB for their in-memory data engine. ([pricing](https://mode.com/compare-plans))

### SQL Tooling & Language Engines

#### Free & Open Source

- [geol](https://github.com/opt-nc/geol) - A command line tool to efficiently show end-of-life dates for a number of products in your terminal using the [`endoflife.date`](https://endoflife.date) API, makes it possible to export the whole `endoflife.date` database as a fully featured DuckDB file.
- [Malloy](https://www.malloydata.dev/) - Malloy is an experimental language for describing data relationships and transformations. Malloy connects to BigQuery, Snowflake, Trino, and Postgres, and natively supports DuckDB.
- [SQLGlot](https://github.com/tobymao/sqlglot) - Python transpiler that translates between 24 different SQL dialects including DuckDB.

#### Free (Proprietary / Source-Available)

- [KoliLang](https://editor.kolistat.com) - A SAS language engine (DATA step, macros, PROCs) that translates programs to DuckDB SQL — runs natively or fully in the browser on DuckDB-Wasm. (no published license; free to use)

### Fun & Demos

#### Free & Open Source

- [connections.duckdb](https://github.com/tomjakubowski/connections.duckdb) - Play the New York Times Connections Puzzle with DuckDB.
- [ReportBurster](https://github.com/flowkraft/reportburster) - Business Intelligence Done Right - ReportBurster uses DuckDB as its in-process analytics database engine, and for larger workloads, supports ClickHouse too.
- [DataSpoc Lens](https://github.com/dataspoclab/dataspoc-lens) - Virtual warehouse over cloud Parquet. SQL shell, Jupyter/Marimo notebooks, AI natural language queries, and local cache — all powered by DuckDB.
- [stratif.io](https://stratif.io) - Open-source, self-hosted, warehouse-native product analytics. Runs funnels, retention, and paths on DuckDB (and Postgres, Snowflake, ClickHouse, Databricks).
- [DBConvert Streams](https://streams.dbconvert.com/) - Database IDE and migration tool with DuckDB-powered federated SQL.
- [Duckle](https://github.com/SouravRoy-ETL/duckle) - Local-first visual ETL/ELT studio. Drag sources, transforms and sinks onto a canvas; it compiles to plain DuckDB SQL and runs entirely on DuckDB. Open source desktop app, with a built-in MCP server for generating and running pipelines from natural language.
- [HitKeep](https://github.com/PascaleBeier/hitkeep) - Open-source, privacy-first web analytics for traffic, funnels, ecommerce, Search Console, and AI visibility. Runs as a single Go binary with embedded DuckDB.
- [AnkaFlow](https://github.com/targetta/ankaflow) - YAML-based data pipeline framework that runs both locally and fully in-browser designed for data engineers, ML teams, and SaaS developers who need flexible, SQL-powered pipelines.
- [KoliLang](https://editor.kolistat.com) - A SAS language engine (DATA step, macros, PROCs) that translates programs to DuckDB SQL — runs natively or fully in the browser on DuckDB-Wasm.
- [DataCharter](https://github.com/datacharter/datacharter) - Local, contract-governed data explorer. Federates files and databases (Postgres, Snowflake, BigQuery, Excel, and more) through DuckDB — SQL editor, charts, profiling — then hands AI agents a PII-masked, read-only query surface over MCP. Apache-2.0.
- [Pondview](https://github.com/paulmupeters/pondview-bi) - Open-source, DuckDB-powered BI workspace for AI-assisted analysis, SQL, charts, and dashboards.
- [Varan](https://varan.cloud) - Desktop SQL client that runs one query across PostgreSQL, MySQL, DuckDB and CSV/Excel files, allowing multi-source JOINs and data versioning powered by a local-first DuckDB engine.
- [World Cup Scoreline Explorer](https://jacobiusmakes.github.io/parlayapi-notebooks/world-cup-scorelines-duckdb/) - Compare regulation scores across five tournaments by querying match-level Parquet in the browser with DuckDB-Wasm.

#### Free (Proprietary / Source-Available)

- [DuckDB OPFS Todo List App](https://github.com/markwylde/duckdb-opfs-todo-list) - A fully-functional todo list application that demonstrates DuckDB WASM OPFS (Origin Private File System) persistence using a pure functional programming approach. (no LICENSE file in repo)

## Backends

- [DuckDB API](https://github.com/tobilg/duckdb-api) - a TypeScript-based Docker image containing DuckDB, and a Hono framework REST API with JSON or streaming Arrow responses.
- [Mosaic DuckDB Server](https://pypi.org/project/duckdb-server/) - A Python-based server that runs a local DuckDB instance and supports queries over Web Sockets or HTTP, returning data in either Apache Arrow or JSON format.
- [duckdb-server](https://lib.rs/crates/duckdb-server) - A Rust-based server that runs a local DuckDB instance and supports queries over Web Sockets or HTTP/HTTPS, returning data in either Apache Arrow or JSON format.
- [Hydra ETL](https://github.com/bejaouibechir/Hydra) - Declarative YAML ETL engine that can run each transformation step on DuckDB or pandas.

## Libraries Powered by DuckDB

- [Ibis Project](https://ibis-project.org/) - A DataFrame API for interacting with DuckDB (and other compute engines).
- [Narwhals](https://github.com/narwhals-dev/narwhals) - Lightweight and extensible compatibility layer between dataframe libraries, supports DuckDB.
- [SQLFrame](https://github.com/eakmanrq/sqlframe) - Implements the PySpark DataFrame API in order to enable running transformation pipelines directly on database engines such as DuckDB.
- [Mosaic](https://idl.uw.edu/mosaic/) - An extensible framework for linking databases and interactive views.
- [Fugue](https://github.com/fugue-project/fugue/) - A unified interface for distributed computing. Fugue executes SQL, Python, Pandas, and Polars code on Spark, Dask and Ray without any rewrites.
- [Splink](http://github.com/moj-analytical-services/splink) - A free Python library for fast, accurate data deduplication and record linkage.
- [Simple-data-analysis](https://github.com/nshiab/simple-data-analysis) - Easy-to-use and high-performance JavaScript library for data analysis.
- [duckdb_fdw](https://github.com/alitrack/duckdb_fdw) - DuckDB Foreign Data Wrapper for PostgreSQL.
- [@jetblack/duckdb-react](https://github.com/rob-blackbourn/jetblack-duckdb-react) - A context manager for React and DuckDB-Wasm.
- [QuackOSM](https://github.com/kraina-ai/quackosm) - A Python library for downloading and transforming raw OpenStreetMap data into GeoParquet files.
- [PyGWalker](https://kanaries.net/pygwalker) - A Python library that turns your dataframe into an interactive UI for data visualization.
- [flapi](https://github.com/DataZooDE/flapi) - An API Framework that heavily relies on the power of DuckDB and DuckDB extensions. Ready to build performant and cost-efficient APIs on top of BigQuery or Snowflake for AI Agents and Data Apps.
- [smallpond](https://github.com/deepseek-ai/smallpond) - A distributed data processing framework by DeepSeek built on DuckDB and 3FS.
- [BemiDB](https://github.com/BemiHQ/BemiDB) - PostgreSQL read replica optimized for analytics, using DuckDB.
- [jsqltranspiler](https://github.com/starlake-ai/jsqltranspiler) - Rewrite BigQuery, Redshift, Snowflake and Databricks queries into DuckDB-compatible SQL.
- [SQLRooms](https://sqlrooms.org/) - An open-source react framework for single-node data analytics powered by DuckDB.
- [Omilayers](https://github.com/dkioroglou/omilayers) - A Python library for efficient data management that wraps the APIs of SQLite and DuckDB and offers a high-level interface analytical tasks that involve fast storage, processing and retrieval of data.
- [Unleasharp.DB.DuckDB](https://github.com/TraberSoftware/Unleasharp.DB.DuckDB) - Lightweight DuckDB query-building client for C#.
- [Snowflake Emulator](https://github.com/nnnkkk7/snowflake-emulator) - A lightweight Snowflake emulator built with Go and DuckDB for local development and testing.
- [DuckDB.EFCoreProvider](https://github.com/skuirrels/DuckDB.EFCoreProvider) - Entity Framework Core provider for DuckDB and DuckLake, with LINQ, writes, migrations, bulk ingestion, and Parquet-backed tiered storage for .NET.
- [Vane](https://github.com/AstroVela/vane) - A multimodal-native engine for AI workloads, built on a DuckDB fork with Python and SQL interfaces.
- [ds-agent-playbook](https://github.com/udbhav-shrinet/ds-agent-playbook) - Autonomous, zero-bloat recipes for Data Science pipelines: automated EDA, deterministic data cleansing, and feature hypothesis synthesis powered by Polars & DuckDB.
- [SQLProvider](https://github.com/fsprojects/SQLProvider) - F# type provider for SQL databases with a DuckDB provider (SQLProvider.DuckDb): typed LINQ queries and CRUD over the database schema.
- [AVA](https://github.com/antvis/AVA) - A TypeScript framework for AI data analysis with DuckDB queries across files and databases, reusable metric definitions, and interactive reports that include the executed SQL and results.
- [AlphaKiln](https://github.com/GSX-Eis/alphakiln) - A Python quantitative factor research harness that keeps validated market bars and evaluation results in local DuckDB databases and reads Parquet factor values through DuckDB views, with a CLI and a stdio MCP server.
- [Kiseri](https://github.com/riipandi/kiseri) - A SQL query builder for Rust with a DuckDB dialect and driver, compiling method chains into SQL with bound parameters.

## DuckDB Clients and UIs

### Web Clients (WebAssembly)

- [Online DuckDB Shell](https://shell.duckdb.org/) - Online DuckDB shell powered by DuckDB-Wasm.
- [SQL Workbench](https://sql-workbench.com) - DuckDB-Wasm based SQL Workbench for running queries on local or remote data, being able to show data as tables or visually as graphs, and sharing queries via URLs.
- [DuckDB Terminal](https://terminal.sql-workbench.com/) - Online DuckDB shell powered by DuckDB WASM and Ghostty.
- [SQL Workbench Embedded](https://embedded.sql-workbench.com) - A lightweight JavaScript library that turns SQL code blocks into interactive, browser-based database environments. Powered by DuckDB WASM.
- [Sekuel Playground](https://sekuel.com/playground/) - Query your local Parquet, CSV, JSON. Your data will not be sent out of the device you are using.
- [Codapi](https://codapi.org/duckdb/) - Embed executable code snippets directly into your product documentation, online course or blog post.
- [QuackDB](https://github.com/mattf96s/QuackDB) - Open-source in-browser DuckDB SQL playground and editor.
- [Sidequery](https://sidequery.ai) - Sidequery is a privacy-preserving DuckDB-powered query editor & data exploration tool for local & remote data.
- [Duck-UI](https://github.com/caioricciuti/duck-ui) - Duck-UI is a web-based interface for interacting with DuckDB with a SQL editor, data import/export, data explorer, query history, theme toggle and keyboard shortcuts.
- [SQLRooms](https://sqlrooms.org/) – React app framework for small to mid-sized data analytics powered by DuckDB-WASM.
- [PondPilot](https://pondpilot.io) - Open-source, 100% client-side data exploration tool that enables users to analyze local and remote data using SQL. Zero-copy direct access to local datasets sets PondPilot apart from similar tools. It runs entirely in the browser—no servers, no cloud uploads, and no setup required.
- [Preswald](https://github.com/StructuredLabs/preswald) - WASM packager for Python-based interactive data apps.
- [Medama](https://github.com/medama-io/medama) - Self-hostable, privacy-focused website analytics.
- [dbxlite](https://dbxlite.com/) - Open-source (MIT) SQL workbench for DuckDB that runs in the browser on DuckDB-Wasm, or as the UI for `duckdb -ui` via `npx dbxlite-ui` to query files on disk with native DuckDB. Also supports BigQuery and Snowflake.
- [DuckQuery](https://github.com/Chenkeliang/duckdb-query) - Open-source visual SQL workbench to query local files (CSV/Excel/Parquet/JSON) and remote databases (MySQL/PostgreSQL) in one cross-source JOIN, plus AI text-to-SQL. Browser demo runs on DuckDB-Wasm; the full version self-hosts via Docker.
- [csvtodashboard](https://csvtodashboard.com/csv-sql-query) - Free SQL-on-CSV in the browser via DuckDB-Wasm — no signup, no upload, files stay on-device.
- [ParquetKit](https://parquetkit.com) - Browser-based Parquet viewer, SQL workbench and converter powered by DuckDB-Wasm. Fully client-side — files never leave your device.
- [Bedevere](https://bedeverewise.app) - Tabular data visualizer and DuckDB SQL editor on DuckDB-Wasm: open CSV/Parquet/JSON/Arrow locally, chart results with a grammar-of-graphics `VISUALIZE` syntax, and embed it anywhere via npm component or a one-line iframe.
- [Telemetry SQL Playground](https://telemetry.sh/sql/playground) - Browser-based, read-only SQL playground powered by DuckDB-Wasm, with synthetic structured-event datasets.
- [ExploreMyData](https://exploremydata.com) - Browser-based data explorer on DuckDB-Wasm: open CSV, Excel, JSON, Parquet, Arrow, Avro, SQLite and DuckDB files up to 1GB, chain filter/join/pivot/aggregate steps that each emit DuckDB SQL, write SQL directly, chart, and export. Files never leave the device.
- [DBConvert Parquet Viewer](https://streams.dbconvert.com/parquet-viewer) - Browser-based Parquet viewer on DuckDB-Wasm. Reads the schema, row groups, compression codecs and column statistics, runs read-only SQL over the file and exports results as CSV. [Avro](https://streams.dbconvert.com/avro-viewer) and [JSONL/NDJSON](https://streams.dbconvert.com/jsonl-viewer) viewers use the same engine. Files are opened through a browser file handle and are not uploaded.
- [Parquetly](https://www.parquetly.com) - Browser-based Parquet viewer on DuckDB-Wasm. Shows the schema, row groups and column chunk statistics, runs SQL over the file, and exports to CSV or JSON. Files are read locally and are not uploaded.
- [NoDOM](https://github.com/osullivj/nodom) - Open-source C++ framework for browser apps that uses DuckDB-Wasm to run SQL for its chart and table widgets.
- [Blinkql](https://blinkql.karthik.nz) - Open-source SQL workbench on DuckDB-Wasm for CSV, TSV, Excel, Parquet, JSON, DuckDB and SQLite files, running fully in the browser.
- [DevTransform CSV SQL Studio](https://devtransform.pages.dev/convert/large-csv-sql-studio/) - Browser-based DuckDB-Wasm workbench for querying local CSV, Excel (.xlsx), TSV, and Parquet files with zero server uploads.
- [ParquetView](https://www.parquetview.com/) - Browser-based viewer for Parquet, CSV and JSON files on DuckDB-Wasm. Profiles every column on open, runs SQL, reads remote files with range requests, and exports to CSV, Excel or Parquet. Local files are not uploaded.
- [conv.earth](https://conv.earth/sql) - Browser-based spatial SQL on GIS files (Shapefile, GeoJSON, KML, GeoPackage) using DuckDB-Wasm and the spatial extension, alongside a GDAL-based format converter. Files are processed locally.
- [AutoMKS Data](https://data.automks.com) - Query Excel, CSV, Parquet and JSON files with SQL, or paste an Excel formula and get the DuckDB SQL for it.
- [Parqueter](https://parqueter.com/) - Parquet file viewer and validator that uses DuckDB-Wasm to inspect schemas, check row groups for read errors, and export filtered rows to CSV, Excel, or JSON in the browser.

## SQL Clients and IDE that Support DuckDB

- [Harlequin](https://harlequin.sh) - The DuckDB IDE (TUI) for your terminal.
- [qStudio](https://www.timestored.com/qstudio/) - A free SQL tool specialized for data analysts. It runs on every operating system and allows easy browsing of tables and charting of results.
- [DuckDB SQL Tools](https://marketplace.visualstudio.com/items?itemName=RandomFractalsInc.duckdb-sql-tools) - Free DuckDB SQL Tools for VS Code IDE. [Premium version available](https://github.com/RandomFractals/pro-data-tools/blob/main/duckdb-tools.md#duckdb-pro-tools) with advanced features.
- [VSCode SQLTools](https://marketplace.visualstudio.com/items?itemName=Evidence.sqltools-duckdb-driver) - Free open-source VSCode extension to query and explore your DuckDB databases with latest DuckDB support.
- [DBeaver](https://dbeaver.com) - DBeaver is a universal database access and development tool that can be used to connect almost any type of database.
- [DataGrip](https://www.jetbrains.com/datagrip/) - Paid SQL IDE by JetBrains that supports many different database technologies, including DuckDB.
- [Duckling](https://github.com/l1xnan/duckling) - A fast viewer for CSV/Parquet files and DuckDB/SQLite, based on Tauri.
- [rsql](https://github.com/theseus-rs/rsql) - CLI for DuckDB, LibSQL, MariaDB, MySQL, PostgreSQL, SQLite3 and SQL Server.
- [SQL DATA LENS](https://sqldatalens.com/build-in-support-for-duckdb/) - A lightweight, commercial SQL IDE that supports different DBMS, including DuckDB. The focus is on performance and special DBMS features.
- [Dataflare](https://dataflare.app) - Simple easy-to-use database manager, supports DuckDB, PostgreSQL, MySQL, SQL Server, SQLite etc.
- [rainfrog](https://github.com/achristmascarl/rainfrog) - A database TUI with experimental support for DuckDB.
- [marimo](https://marimo.io) - Unified data & AI platform that lets you work with SQL and Python with native support for DuckDB.
- [jupysql](https://pypi.org/project/jupysql/) - Run SQL in Jupyter/IPython via a %sql and %%sql magics, with support for DuckDB.
- [magic_duckdb](https://pypi.org/project/magic-duckdb/) - DuckDB native %dql and %%dql magics for Jupyter/IPython.
- [AmoxSQL](https://github.com/DSandovalFlavio/AmoxSQL) - The Modern Codex for Local Data Analysis. A high-performance, local-first IDE built specifically for DuckDB.
- [tuitab](https://github.com/denisotree/tuitab) - A Rust TUI for fast, in-depth analytics on large datasets (CSV, JSON, Parquet, Excel, SQLite) powered by DuckDB.
- [Tad](https://www.tadviewer.com) - A fast, free, cross-platform tabular data viewer application powered by DuckDB.
- [Mongrel](https://www.visorcraft.com/duckdb) - Paid desktop database workbench with DuckDB support, including isolated transactions, transactional migrations, physical backups, and remote import from Parquet and CSV.
- [DuckDB Lens](https://plugins.jetbrains.com/plugin/33853-duckdb-lens-duckdb-database-file-viewer) - Read-only DuckDB database file viewer for JetBrains IDEs: schema tree, paged tables of any size, constant memory. Sibling Lens viewers cover SQLite, Parquet, Excel and Jupyter files.
- [1bench](https://1bench.dev/duckdb) - Paid cross-platform desktop client supporting DuckDB alongside two dozen other databases, including relational, document, key-value, vector and search engines.
- [LibreDB Studio](https://github.com/libredb/libredb-studio) - Browser-based SQL IDE that opens DuckDB database files alongside PostgreSQL, MySQL, ClickHouse and other engines, with a schema explorer and JSON EXPLAIN plans. MIT licensed, runs as a container or Helm chart.
- [Beekeeper Studio](https://www.beekeeperstudio.io) - Free, open-source SQL editor and database manager with native support for DuckDB, MySQL, Postgres, SQLite, SQL Server, and more.
- [VisuaLeaf](https://visualeaf.com/database/duckdb/) - Visual database workspace with DuckDB support, featuring a visual SQL query builder, data editor, ERD diagrams, and database management tools for DuckDB, PostgreSQL, MySQL, SQLite, SQL Server, MongoDB, and more.
- [DGopher](https://github.com/saanuregh/dgopher) - Free, open-source native desktop database client with DuckDB built in that also connects to PostgreSQL, MySQL, ClickHouse, SQLite and Redis. Drop a CSV, Parquet or JSON file on the window to query it in place. Apache 2.0 licensed, for Linux, macOS and Windows.
- [DBine](https://github.com/addlayer-io/dbine) - Free, open-source (Apache 2.0) desktop database manager for macOS, Windows and Linux. It opens DuckDB databases alongside 130+ databases and cloud services, and its notebooks join query results from several databases locally with DuckDB SQL.
- [SQLly](https://sqlly.app) - Commercial cross-platform SQL client with IntelliSense and schema intelligence that opens DuckDB databases alongside PostgreSQL, MySQL, SQL Server, SQLite, Redis and more.
- [Tabularis](https://github.com/TabularisDB/tabularis) - Free, open-source desktop SQL client for Windows, macOS and Linux. Its installable DuckDB plugin supports local and in-memory databases, schema browsing, SQL queries and row editing.
- [Pilotbase](https://github.com/icedsg/pilotbase) - Database client that opens DuckDB files alongside PostgreSQL, MySQL, SQLite, MongoDB and vector databases, with a SQL editor, schema tree and SQL export. MIT licensed, runs in Docker or as a desktop app.
- [DuckLocal](https://github.com/JetSquirrel/DuckLocal) - Open-source desktop workspace built on DuckDB for querying local CSV, Parquet, JSON, Excel, and DuckDB files, with a SQL editor, visualizations, and interactive dashboards.
- [dbxlite for VS Code](https://marketplace.visualstudio.com/items?itemName=dbxlite.dbxlite) - Freemium VS Code extension with DuckDB 2.0 bundled. Queries CSV, Parquet, JSON, Excel and DuckDB files and S3, and joins them with PostgreSQL and MySQL sources. Also connects to SQLite and Databricks.
- [NiceDB](https://github.com/maxib0n/NiceDB) - Open-source desktop database client with DuckDB support, including query plans and Parquet import and export.
- [OrcaQ](https://github.com/cin12211/orca-q) - Free, open-source (MIT) desktop database editor that opens DuckDB files alongside PostgreSQL, MySQL, SQLite and more, with streamed query results, schema diff between two DuckDB files and a read-only MCP server.
- [DbSchema](https://dbschema.com/databases/duckdb/) - Commercial visual database designer with a free Community Edition. Opens DuckDB files to draw ER diagrams of tables and views, run SQL queries and generate HTML schema documentation.
- [aantje](https://aantje.dev/) - Free, open-source (MIT) VS Code extension for exploring DuckLake catalogs backed by DuckDB, SQLite or PostgreSQL: browse schemas, tables and snapshots, run SQL with IntelliSense, and monitor table health, storage and growth.
- [QoreDB](https://github.com/QoreDB/QoreDB) - Open-core desktop SQL client built with Rust and Tauri that opens DuckDB files and MotherDuck databases and queries local CSV and Parquet files. Its paid tier uses DuckDB to join data across connections to other databases.
- [QueryAST Lens](https://github.com/Hemlig371/queryast-lens) - Cross-platform SQL query workbench that queries DuckDB files and visualizes the parsed statement as an AST graph with dependency highlighting.
- [TauSQL](https://tauleap.com/product/tausql/) - Desktop app for macOS (Apple Silicon) that imports CSV, TSV and Parquet files into a local DuckDB file and runs SQL on them, with result export to CSV/TSV/Parquet and remote connections to Quack and DuckLake. (proprietary; free core, paid Pro)
- [tablex](https://github.com/tablex-org/tablex) - Open-source (AGPL-3.0) native desktop database client written in Rust. DuckDB is a driver plugin installed from the app: open `.duckdb` files or an in-memory database, and open CSV, TSV, JSON, NDJSON and Parquet files as tables through DuckDB. It also supports PostgreSQL, MySQL, SQLite, MongoDB, Redis, ClickHouse and others.
- [Duckcat](https://github.com/mengdu/duckcat) - Open-source native desktop SQL client for DuckDB on macOS, Windows and Linux, with SQL completion, schema browsing, query history, and result inspection and export.
- [Datapuddle](https://datapuddle.app) - Paid native macOS app (Apple silicon) with DuckDB built in. Opens Parquet, CSV, JSON, `.duckdb` and spatial files (GeoJSON, GeoPackage, Shapefile, FlatGeobuf) and queries them in place, with column profiles in each header, `EXPLAIN ANALYZE` plans as a tree or waterfall, and Postgres, SQLite, MotherDuck and S3 connections.
- [Gadwal](https://gadwal.dev/) - Native macOS SQL client that opens DuckDB databases and queries local Parquet files as DuckDB views. Commercial with a free tier.
- [omni-sql](https://github.com/cccadet/omni-sql) - Desktop SQL IDE that imports query results from PostgreSQL, MySQL, SQL Server, Oracle and MongoDB into embedded DuckDB and joins them with local CSV and Parquet files. MIT.
- [VisiData](https://github.com/saulpw/visidata) - Terminal spreadsheet multitool for exploring and arranging data, with a native DuckDB loader.
- [Tabletist](https://github.com/igor-alexandrov/tabletist) - Free, open-source (MIT) native desktop database client written in Rust, for Linux, macOS and Windows. Opens DuckDB database files and CSV, Parquet, JSON and Excel files as tables through DuckDB, and can join them with live PostgreSQL, MySQL and SQLite tables.
- [Querithm](https://github.com/dev-taosif-net/querithm) - Free, open-source (GPL-3.0) desktop SQL IDE for Windows, macOS and Linux. Opens DuckDB files, read-only until you allow writes, and in-memory databases, with autocomplete, row editing, file import, and estimated and `EXPLAIN ANALYZE` query plans. Also connects to SQL Server, PostgreSQL, MySQL, Oracle, ClickHouse, SQLite and others.
- [DataPup](https://github.com/DataPupOrg/DataPup) - Free, open-source (MIT) desktop database client for macOS, Windows and Linux that opens DuckDB files alongside SQLite, PostgreSQL, MySQL, MariaDB and ClickHouse, with a SQL editor, row editing and an optional AI assistant that uses your own API key.

## Projects Powered by DuckDB

- [NBA Monte Carlo](https://github.com/matsonj/nba-monte-carlo) - Monte Carlo simulation of the NBA season, leveraging Meltano, dbt, DuckDB and Evidence.
- [Datadex](https://github.com/davidgasquez/datadex/) - Open-source and local-friendly data platform to collaborate on Open Data using DuckDB, Dagster, dbt, and Quarto.
- [`endoflife.date` database](https://www.kaggle.com/datasets/adriensales/endoflife-date-database) - Daily dumps of endoflife.date data.
- [`transfermarkt-datasets`](https://github.com/dcaribou/transfermarkt-datasets) - Curated football datasets from [Transfermarkt](https://www.transfermarkt.co.uk/).
- [duckdb-embedding-search](https://github.com/patricktrainer/duckdb-embedding-search) - A search engine for DuckDB that uses embedding vectors to find similar documents.
- [DuckDB PyPI stats live dashboard](https://duckdbstats.com/) - Live dashboard of PyPI downloads using DuckDB, dbt, Evidence and MotherDuck with code source to build your own.
- [PyStack't](https://github.com/LienBosmans/pystackt) - Python package that supports data preparation for object-centric process mining.
- [Georgia State University Book Prices](https://crimede-coder.com/graphs/GSUBooksQuery) - DuckDB powered WASM app where you can search how much students spend on books at Georgia State University.
- [duckdb-claude-slack](https://github.com/sidequery/duckdb-claude-slack) - A Slack data analysis agent powered by DuckDB and Claude Code.
- [Ducklings](https://github.com/tobilg/ducklings) - A minimal DuckDB WASM build for browsers and serverless environments like Cloudflare Workers.
- [msgvault](https://github.com/wesm/msgvault) - Archive a lifetime of email and chat. Offline search, analytics, and AI query over your full message history. Powered by DuckDB.
- [datagenerator2](https://github.com/uwegeercken/datagenerator2) - Generates random data, allowing to define dependencies between individual fields and varying/definable distribution of field values.
- [Overture Places UA](https://github.com/xtrustinfo/overture-places-ua) - Extract all Ukrainian POIs from Overture Maps releases into CSV or Parquet with a single DuckDB query.
- [dlt-dbt-duckdb-evidence](https://github.com/Ddscully/dlt-dbt-duckdb-evidence) - End-to-end pipeline over seven public data sources in a single DuckDB file, using dlt, dbt, Polars, Dagster and Evidence. Rebuilds from live sources on every push and publishes the DuckDB file and per-table Parquet monthly.
- [Caso Abierto](https://caso-abierto.christianvadillo.workers.dev) - Detective game where each case file is a set of Parquet tables queried with SQL, running DuckDB-WASM in the browser.
- [SixSentences](https://github.com/SixSentences/sixsentences) - Self-hostable research workspace that compiles boolean literature-search queries to SQL and runs them offline with DuckDB over versioned Parquet snapshots of a scholarly corpus.
- [GTFS Scorecard](https://github.com/ChelseaKR/gtfs-scorecard) - Data-quality grades for 2,400+ public transit (GTFS) feed records. DuckDB builds the cross-agency query layer and a public Parquet table that DuckDB can query over HTTP, and the site's SQL page runs DuckDB-WASM in the browser.
- [PH Catalog](https://github.com/sarthakagrawal927/ph-catalog) - Resumable local Product Hunt catalogue and analytics pipeline that normalizes records into DuckDB and exports verified Parquet snapshots.
- [AskCSV](https://github.com/Sahilll15/askcsv) - Ask questions about a CSV in plain English. The file is loaded into DuckDB-WASM in the browser, a model writes a read-only DuckDB query from the schema alone, and failed queries are repaired automatically.
- [GitHub Repo Analytics](https://github.com/exmergo/github-repo-analytics) - GitHub Actions template that collects a repository's traffic, stars, downloads, and issue/PR activity into a DuckDB file, modeled with dbt and MetricFlow, keeping traffic history beyond GitHub's 14-day limit.
- [Dublin bikes + weather pipeline](https://malavnaik.com/projects/dublin-bikes-pipeline/) - Example pipeline that loads Dublinbikes station snapshots and Met Éireann weather into DuckDB, models them with dbt into a tested star schema, and publishes the marts as Parquet with an in-browser DuckDB-WASM query console.
- [Qiita-MIINT](https://the-miint.github.io/qiita/) - Qiita is a scalable, multi-omic platform for managing, processing, and analyzing microbiome data, built entirely around DuckDB and the MIINT extension.
- [OpenMat Live](https://openmatlive.com/) - Offline-first US high school folkstyle wrestling tournament platform that publishes deterministic DuckDB snapshots and queries live brackets and standings in the browser with DuckDB-Wasm and OPFS.
- [trove](https://github.com/cbetz/trove) - Public-domain U.S. healthcare filings (CMS HCRIS Medicare Cost Reports, IRS Form 990 Schedule H, and FDA novel drug approvals) published as HTTPS Parquet tables queryable with DuckDB, plus companion Claude Code skills.
- [AHEADDB](https://github.com/nazeeh111/AHEADDB) - Predicts future outcomes from PostgreSQL data and uses DuckDB to generate sample datasets and explore how predictions are made locally.
- [Dubai SQL Explorer](https://github.com/taza-ae/dubai-sql-explorer) - Browser SQL workbench over 80 open tables about Dubai, running on DuckDB-WASM, with 17 ready questions to start from.

## Integrations

- [dbt-duckdb](https://github.com/jwills/dbt-duckdb) - DuckDB dbt adapter.
- [data load tool - DuckDB destination](https://dlthub.com/docs/dlt-ecosystem/destinations/duckdb) - Extract and load data from APIs to DuckDB using dlt.
- [target-duckdb](https://hub.meltano.com/loaders/target-duckdb/) - Load data to DuckDB based on Singer spec.
- [Airbyte DuckDB destination](https://docs.airbyte.com/integrations/destinations/duckdb/) - Load data to DuckDB with Airbyte.
- [Kestra DuckDB plugin](https://kestra.io/plugins/plugin-jdbc-duckdb) - Run queries with DuckDB to schedule data transformations and process automations and run event-driven anomaly detection pipelines.
- [SQLFlow](https://github.com/turbolytics/sql-flow) - Enables SQL-based stream processing, powered by DuckDB.
- [nf-sqldb](https://github.com/nextflow-io/nf-sqldb) - This plugin provides support for interacting with SQL databases in Nextflow scripts.
- [MindsDB](https://github.com/mindsdb/mindsdb) - The platform for customizing AI from enterprise data. [MindsDB integrates with DuckDB](https://docs.mindsdb.com/integrations/data-integrations/duckdb), making data from DuckDB accessible to a diverse range of AI/ML models.
- [sqlite2duckdb](https://github.com/dridk/sqlite2duckdb) - A CLI tool to convert SQLite database to DuckDB.
- [nodbi](https://docs.ropensci.org/nodbi/) - NoSQL Database Connector for R, providing a common API across Elasticsearch, CouchDB, MongoDB, SQLite, PostgreSQL, and DuckDB.
- [duckplyr](https://tidyverse.github.io/duckplyr/) - Drop-in replacement for dplyr in R that uses DuckDB for performance.
- [kwack](https://github.com/rayokota/kwack) - In-Memory Analytics for Kafka using DuckDB.
- [PSDuckDB](https://github.com/dfinke/PSDuckDB) - A PowerShell module for DuckDB integration.
- [duckdb-tableau-connector](https://github.com/MotherDuck-Open-Source/duckdb-tableau-connector) - DuckDB Tableau connector.
- [duckdb-power-query-connector](https://github.com/MotherDuck-Open-Source/duckdb-power-query-connector) - DuckDB Power Query Custom Connector.
- [metabase_duckdb_driver](https://github.com/MotherDuck-Open-Source/metabase_duckdb_driver) - Metabase DuckDB Driver shipped as 3rd party plugin.
- [xlDuckDb](https://github.com/RusselWebber/xlDuckDb) - Excel addin to run DuckDB queries in Excel.
- [Hasura DuckDB Connector](https://github.com/hasura/ndc-duckdb) - Allows connecting to a DuckDB database or a MotherDuck-hosted DuckDB database through a GraphQL API.
- [Ontop](https://ontop-vkg.org/guide/databases/duckdb.html) - Allows to create Virtual Knowledge Graphs directly from DuckDB.
- [jOOQ](https://www.jooq.org/) - Type safe querying of DuckDB (and many other RDBMS) from Java. A [transpiler](https://www.jooq.org/translate/) from and to DuckDB is also available.
- [manifold-sql (DuckDB for Java)](https://github.com/manifold-systems/manifold/blob/master/docs/articles/duckdb_info.md) - Use native DuckDB SQL of any complexity directly & type-safely in Java source with comprehensive IntelliJ support.
- [The Quack is Back: SAS/ACCESS Meets DuckDB](https://communities.sas.com/t5/SAS-Communities-Library/The-Quack-is-Back-SAS-ACCESS-Meets-DuckDB/ta-p/969374) - SAS/ACCESS engine support for DuckDB.
- [duckdb-teradata](https://github.com/duckdb/duckdb-teradata) - Teradata connector.
- [Kotlin DataFrame](https://kotlin.github.io/dataframe/duckdb.html) - Supports reading from DuckDB databases using JDBC.
- [Sidemantic](https://github.com/sidequery/sidemantic) - A semantic layer with DuckDB integration.
- [Cloudflare R2 Data Catalog connector](https://developers.cloudflare.com/r2/data-catalog/config-examples/duckdb/) - Connect to Cloudflare R2 Data Catalog with DuckDB.
- [Enrich.sh](https://enrich.sh) - Lightweight event ingestion that stores JSON events as Parquet in R2, queryable directly from DuckDB.
- [DuckDB VBA](https://github.com/EtienneLenoir/duckdb-vba) - Excel/VBA integration for DuckDB using the native C API through a lightweight DLL bridge. Supports Range/Array ingestion, dictionary lookups, Parquet/CSV/JSON workflows, SQLite/PostgreSQL connectivity, and Access-to-DuckDB migration.
- [OrionBelt Semantic Layer](https://github.com/ralfbecher/orionbelt-semantic-layer) - Open-source semantic sidecar that compiles YAML semantic models to optimized SQL across 8 engines including DuckDB. Ships with an `ob-duckdb` driver, REST + Arrow Flight SQL + Postgres wire surfaces, and a baked-in DuckDB quickstart on Colab.
- [DuckDBExcelAddin](https://github.com/sonhn85/DuckDBExcelAddin) - A native Microsoft Excel XLL add-in for querying Excel ranges with DuckDB SQL and parameter binding. Supports DuckDB 2.0.
- [Bruin](https://github.com/bruin-data/bruin) - Data pipeline CLI that runs SQL and Python transformations with built-in quality checks, using DuckDB as one of its supported platforms.
- [ingestr](https://github.com/bruin-data/ingestr) - CLI tool to copy data between databases and SaaS sources, with DuckDB supported as both a source and a destination.
- [omniload](https://github.com/panodata/omniload) - Polyglot data loader for ETL, warehousing and more, based on dlt. Supports 140+ source/destination adapters. Derived from ingestr v0 (MIT).
- [Scherlok](https://github.com/rbmuller/scherlok) - Data quality monitoring CLI that profiles tables and detects anomalies (volume, freshness, schema drift, NULL rates, distributions) without configuration; DuckDB is one of its connectors and backs its built-in demo.
- [Filament MotherDuck sink](https://github.com/galaxy-io/filament/blob/main/docs/pages/connectors/sinks/motherduck.mdx) - Load data from databases and SaaS APIs to MotherDuck with Filament, using full, incremental or CDC replication. Writes through DuckDB's native MotherDuck extension and appender.
- [semlayer](https://github.com/semlayer-dev/semlayer) - Infers a semantic layer (join keys, measures, required filters) from a DuckDB file with `semlayer infer duckdb:<file>` and serves it to AI agents over MCP. Also reads Snowflake, BigQuery and PostgreSQL.
- [Infino](https://github.com/infino-ai/infino) - Embedded BM25, vector and SQL search library that stores each table as standard Parquet with the search index inside the file, so DuckDB can query the same files with `read_parquet` and no export step ([guide](https://infino.ai/docs/guides/parquet-interop)). (Apache-2.0)
- [DOSI](https://dosi.datus.ai/) - Compiles metric queries from Apache Ossie models to SQL and runs them locally against DuckDB files through a CLI or MCP server. (proprietary)
- [OLake Go](https://olake.io/docs/integrations/duckdb/) - Open-source EL (Extract-Load) platform that writes Apache Iceberg tables or Parquet files to object storage. DuckDB queries the Iceberg tables it writes by attaching the Iceberg REST catalog with the `iceberg` extension.

## Client-Server Setups

- [Crunchy Data Warehouse](https://www.crunchydata.com/products/warehouse) - Fully managed DBaaS based in PostgreSQL integrated with DuckDB.
- [MotherDuck](https://motherduck.com/) - A serverless cloud data warehouse powered by DuckDB.
- [MyDuck Server](https://github.com/apecloud/myduckserver) - A server wrapping DuckDB with MySQL and PostgreSQL wire protocol support.
- [pg_analytics](https://github.com/paradedb/pg_analytics) - PostgreSQL extension embedding DuckDB-in-PostgreSQL for fast on-disk and remote object storage analytics from Postgres. Built as a Foreign Data Wrapper with full query pushdown to DuckDB. Integrates easily with ParadeDB.
- [pg_duckdb](https://github.com/duckdb/pg_duckdb) - DuckDB-powered PostgreSQL for high-performance apps & analytics.
- [pg_mooncake](https://github.com/Mooncake-Labs/pg_mooncake) - A PostgreSQL extension that adds native column store tables with DuckDB.
- [GizmoSQL - Arrow Flight SQL Server](https://github.com/gizmodata/gizmosql) - A C++ implementation of the [Arrow Flight SQL protocol](https://arrow.apache.org/docs/format/FlightSql.html) that runs in a client-server setup with DuckDB or SQLite as backends.
- [Porter](https://github.com/TFMV/porter) - A Go-based implementation of a DuckDB Arrow Flight SQL Server.
- [Termux DuckDB package](https://packages.termux.dev/apt/termux-main/pool/main/libd/libduckdb/) - DuckDB CLI client for the Termux Android terminal emulator.
- [pg_lake](https://github.com/snowflake-labs/pg_lake) - `pg_lake` integrates Iceberg and data lake files into Postgres. Uses DuckDB to execute queries.
- [AliSQL](https://github.com/alibaba/AliSQL) - A MySQL branch originated from Alibaba Group. Integrates DuckDB as a native storage engine.
- [rawquery](https://rawquery.dev) - Managed analytical platform pairing DuckDB compute with Iceberg storage on S3. Postgres wire protocol, CLI, and Python API.
- [Layerbase](https://layerbase.com/db/duckdb) - Managed DuckDB 2 hosting with a browser query console, REST API and CLI, plus [DuckLake](https://layerbase.com/ducklake) with a PostgreSQL catalog and Cloudflare R2 or AWS S3 storage, alongside 18 other database engines under one account. Databases scale to zero when idle and wake on connect.
- [VillageSQL](https://github.com/villagesql/vsql-duckdb) - Aggregate Parquet, CSV and JSON in object storage from SQL, with DuckDB embedded in MySQL.
- [Hardcharger](https://github.com/gizmodata/hardcharger) - An open-source DuckDB server using [Chargewire](https://github.com/gizmodata/chargewire) (HTTP and Apache Arrow), with authentication, concurrent sessions, a desktop app for macOS and Windows, and ADBC, JDBC, ODBC, and JavaScript clients.
- [SlackerDB](https://github.com/robotslacker/slackerdb) - Java-based service that exposes DuckDB over the PostgreSQL wire protocol.
- [GizmoData Cloud](https://gizmodata.com/cloud) - Managed Hardcharger (DuckDB) and GizmoSQL servers on AWS, Google Cloud or Azure. Create DuckLake catalogs or connect an existing Apache Iceberg REST catalog (such as Apache Polaris or Lakekeeper), and mount them on any number of clusters.
- [Quack on Demand](https://github.com/starlake-ai/qod) - Multi-tenant gateway serving DuckDB and DuckLake over Arrow Flight SQL and DuckDB's native Quack protocol, with pluggable authentication (DB/JWT/OIDC), table-, row- and column-level security, and read/write-aware routing across pools of DuckDB nodes.
- [ducktape](https://github.com/artie-labs/ducktape) - Lightweight REST API for DuckDB with HTTP/2 streaming support.
- [Limnos](https://github.com/naaico-tech/limnos) - Self-hosted lakehouse that runs DuckDB with DuckLake behind an Arrow Flight SQL gateway, with per-user table grants, scheduled dbt runs and an admin panel.

## Extensions

### [Core Extensions](https://duckdb.org/docs/stable/core_extensions/overview)

Official DuckDB extensions, which can installed via `INSTALL ⟨extension_name⟩`.

- [`arrow`](https://github.com/duckdb/arrow) - A zero-copy data integration between Apache Arrow and DuckDB.
- [`avro`](https://github.com/duckdb/duckdb-avro) - For reading Avro files.
- [`aws`](https://github.com/duckdb/duckdb_aws) - For handling AWS credentials.
- [`azure`](https://github.com/duckdb/duckdb_azure) - For using the Azure Blob storage.
- [`delta`](https://github.com/duckdb/duckdb_delta) - For Delta Lake support.
- [`ducklake`](https://github.com/duckdb/ducklake) - For DuckLake support.
- [`fts`](https://duckdb.org/docs/extensions/full_text_search) - To support full-text search.
- [`iceberg`](https://github.com/duckdb/duckdb_iceberg) - For reading Iceberg tables.
- [`inet`](https://github.com/duckdb/duckdb_inet) - For storing and handling IPv4 and IPv6 Internet addresses.
- [`json`](https://duckdb.org/docs/stable/data/json/overview) - For reading and writing JSON data.
- [`mysql`](https://duckdb.org/docs/extensions/mysql) - To read from and write to MySQL databases.
- [`parquet`](https://duckdb.org/docs/stable/data/parquet/overview) - For reading and writing Parquet data.
- [`postgres`](https://duckdb.org/docs/extensions/postgres) - To read from and write to PostgreSQL databases.
- [`spatial`](https://duckdb.org/docs/extensions/spatial) - Enables geospatial processing.
- [`sqlite`](https://duckdb.org/docs/extensions/sqlite) - To read from and write to SQLite databases.
- [`vss`](https://duckdb.org/docs/extensions/vss) - Add support for vector similarity search.

### [Community Extensions](https://duckdb.org/community_extensions/)

Community-contributed DuckDB extensions, which can be installed via `INSTALL ⟨extension_name⟩ FROM community`.

- [`3fs`](https://github.com/open3fs/duckdb-3fs) - Integrates DuckDB with DeepSeek 3FS distributed file system.
- [`a5`](https://query.farm/products/extensions/a5/) - Pentagon-based geospatial indexing with the A5 global grid.
- [`acp`](https://github.com/sidequery/duckdb-acp) - Embeds AI agents such as Claude Code inside of DuckDB via Agent Client Protocol.
- [`adbc_scanner`](https://query.farm/products/extensions/adbc_scanner/) - Queries other databases from DuckDB using ADBC drivers.
- [`airport`](https://query.farm/products/extensions/airport/) - Queries Apache Arrow Flight services from DuckDB SQL.
- [`bigquery`](https://github.com/hafenkran/duckdb-bigquery) - Integrates DuckDB with Google BigQuery, allowing direct querying and management of BigQuery datasets.
- [`bitfilters`](https://query.farm/products/extensions/bitfilters/) - Builds and queries probabilistic membership filters, including XOR, binary fuse, quotient and Bloom filters.
- [`cache_httpfs`](https://github.com/dentiny/duck-read-cache-fs) - Adds a read caching layer to duckdb filesystem to improve query performance and reduce egress cost.
- [`cache_prewarm`](https://github.com/dentiny/duckdb-cache-prewarm) - A Preloads table data blocks into the buffer pool or OS page cache, inspired by PostgreSQL's pg_prewarm extension.
- [`chsql`](https://github.com/lmangani/duckdb-extension-clickhouse-sql) - ClickHouse SQL Dialect macros for DuckDB.
- [`cronjob`](https://query.farm/products/extensions/cronjob/) - Schedules SQL queries with cron expressions while the DuckDB process is running.
- [`crypto`](https://query.farm/products/extensions/crypto/) - Cryptographic hash functions and HMAC.
- [`curl_httpfs`](https://github.com/dentiny/duckdb-curl-filesystem) - Enhanced HTTP file system with connection pooling, HTTP/2 support, and asynchronous I/O operations.
- [`dash`](https://github.com/gropaul/dash) - Fully local data canvas and dashboarding app within DuckDB.
- [`datasketches`](https://query.farm/products/extensions/datasketches/) - Approximate distinct counts, quantiles and frequent items using Apache DataSketches.
- [`duckherder`](https://github.com/dentiny/duckdb-distributed-execution) - Distributed execution for DuckDB queries.
- [`duckir`](https://github.com/cwida/DuckIR) - Vector similarity search with SQL filters for datasets larger than memory.
- [`duckpgq`](https://github.com/cwida/duckpgq-extension) - Add supports for SQL/PGQ (Property Graph Queries) introduced in the SQL:2023 standard.
- [`elasticsearch`](https://github.com/tlinhart/duckdb-elasticsearch) - Query Elasticsearch indices directly using SQL.
- [`evalexpr_rhai`](https://query.farm/products/extensions/evalexpr_rhai/) - Evaluates the [Rhai](https://rhai.rs) scripting language as part of SQL.
- [`events`](https://query.farm/products/extensions/events/) - Forwards DuckDB query, transaction and connection events to external programs.
- [`finetype`](https://github.com/meridian-online/finetype) - Detects the semantic type of text columns and values (emails, dates, IP addresses, currency amounts) and reports the DuckDB type each can be cast to.
- [`fuzzycomplete`](https://query.farm/products/extensions/fuzzycomplete/) - Performs fuzzy string matching for autocompletion.
- [`gaggle`](https://github.com/CogitatorTech/gaggle) - A DuckDB extension for working with Kaggle datasets.
- [`geosilo`](https://query.farm/products/extensions/geosilo/) - Compact geometry storage with coordinate quantization and delta encoding.
- [`gpudb`](https://github.com/singhpratech/duckdbgpumetaldbram) - GPU-accelerated plain DuckDB SQL on Apple Silicon Metal and NVIDIA CUDA: GROUP BY, joins, filters and top-k run on the GPU when measured faster, with the same answers.
- [`gridpin_ext`](https://github.com/gridpin/duckdb-gridpin) - Offline forward and reverse geocoding in SQL from a local per-country data file built from Overture Maps data.
- [`gsheets`](https://github.com/evidence-dev/duckdb_gsheets) - Read and write Google Sheets using SQL.
- [`h3`](https://github.com/isaacbrodsky/h3-duckdb) - Adds support for the H3 discrete global grid system.
- [`hashfuncs`](https://query.farm/products/extensions/hashfuncs/) - Non-cryptographic hash functions including xxHash, MurmurHash3 and RapidHash.
- [`hostfs`](https://github.com/gropaul/hostfs) - Navigate and explore the local filesystem using SQL.
- [`http_client`](https://query.farm/products/extensions/http_client/) - Makes HTTP GET and POST requests from SQL.
- [`httpserver`](https://query.farm/products/extensions/httpserver/) - DuckDB HTTP API Server and Query Interface.
- [`infera`](https://github.com/CogitatorTech/infera) - A DuckDB extension for in-database inference.
- [`inflector`](https://query.farm/products/extensions/inflector/) - String case conversion, pluralization and singularization functions.
- [`json_schema`](https://query.farm/products/extensions/json_schema/) - JSON Schema draft-07 validation and default-value enrichment.
- [`jsonata`](https://query.farm/products/extensions/jsonata/) - Evaluates JSONata expressions against JSON values in SQL.
- [`lindel`](https://query.farm/products/extensions/lindel/) - Linearization/Delinearization, Z-Order, Hilbert and Morton Curves.
- [`llm_prices`](https://duckdb.org/community_extensions/extensions/llm_prices) - Prices LLM API token counts in SQL offline with `llm_cost(model, input_tokens, output_tokens)` over a bundled, dated table of 146 models from 10 providers, each row linked to its pricing page.
- [`marisa`](https://query.farm/products/extensions/marisa/) - Builds and queries compact MARISA tries for string lookup and prefix search.
- [`miint`](https://the-miint.github.io/duckdb-miint/) - Open, SQL-native tools for microbiome data, from raw sequence and alignment to phylogeny, diversity, and mass spectrometry, built for the scale of modern multi-omic studies.
- [`minijinja`](https://query.farm/products/extensions/minijinja/) - Renders Jinja-compatible templates from SQL using MiniJinja.
- [`ml`](https://github.com/alitrack/duckdb-ml) - Lightweight, columnar-native ML for DuckDB — train + inference, 34 algorithms, zero Python deps.
- [`netquack`](https://github.com/hatamiarash7/duckdb-netquack) - Parsing, extracting, and analyzing domains, URIs, and paths with ease.
- [`observefs`](https://github.com/dentiny/duckdb-filesystem-observability) - I/O observability for DuckDB filesystems with latency statistics and external file cache access insights.
- [`onager`](https://github.com/CogitatorTech/onager) - A DuckDB extension for graph data analytics.
- [`orc`](https://github.com/alitrack/duckdb_orc) - Reads Apache ORC files in pure Rust — all primitives, struct, list, map types and every compression codec (Zlib, Snappy, LZO, LZ4, ZSTD).
- [`orkidea`](https://github.com/Tnsor-Labs/duckdb-orkidea) - Extension to attach Oracle Database and query, join, and write its tables from DuckDB, running filters, joins, and aggregates in Oracle. Built on a Rust ADBC driver that reads Arrow directly, so it needs no Oracle Instant Client.
- [`pfc`](https://github.com/ImpossibleForge/pfc-duckdb) - Read block-indexed PFC-compressed JSONL logs with timestamp filtering — 25% smaller than gzip with minimal S3 egress.
- [`prql`](https://github.com/ywelsch/duckdb-prql) - Run PRQL commands directly within DuckDB.
- [`pst`](https://github.com/intellekthq/duckdb-pst) - Read Microsoft PST files in-place with rich schemas for emails, contacts, appointments, tasks, and more.
- [`python_udf`](https://github.com/alitrack/duckdb-python) - Embedded CPython UDFs for DuckDB — py_eval, py_agg, py_scan, py_register, py_call, py_map.
- [`query_condition_cache`](https://github.com/dentiny/duckdb-query-condition-cache) - Caches query conditions to improve performance for repeated-query workloads.
- [`quickjs`](https://query.farm/products/extensions/quickjs/) - Runs JavaScript from SQL using the QuickJS-NG engine.
- [`radio`](https://query.farm/products/extensions/radio/) - WebSocket and Redis Pub/Sub messaging from SQL.
- [`rapidfuzz`](https://query.farm/products/extensions/rapidfuzz/) - Fuzzy string matching and edit-distance functions using RapidFuzz.
- [`redis`](https://query.farm/products/extensions/redis/) - Reads and writes Redis data from SQL.
- [`scrooge`](https://github.com/pdet/Scrooge-McDuck) - A set of aggregation functions and data scanners on financial data.
- [`shellfs`](https://query.farm/products/extensions/shellfs/) - Allows shell commands to be used for input and output.
- [`stats_duck`](https://github.com/KoliStat/the-stats-duck) - Statistics for tabular and clinical data: descriptive tables (`table_one`), linear models with robust/clustered standard errors, meta-analysis, bootstrap, and a grammar-of-graphics `VISUALIZE` clause that turns queries into Vega-Lite charts.
- [`stochastic`](https://query.farm/products/extensions/stochastic/) - Probability distributions, random sampling and statistical functions.
- [`tensorust`](https://duckdb.org/community_extensions/extensions/tensorust) - Table functions over the Tensorust Data API: private credit (BDC) loan marks and lender disagreements, federal awards that pay banned-list vendors, and a catalog of 145 public-records datasets, with free previews without a key.
- [`tera`](https://query.farm/products/extensions/tera/) - Renders Tera templates from SQL.
- [`textplot`](https://query.farm/products/extensions/textplot/) - Renders text-based bars, sparklines and density plots in query results.
- [`tributary`](https://query.farm/products/extensions/tributary/) - Queries Apache Kafka topics from DuckDB SQL.
- [`tsid`](https://query.farm/products/extensions/tsid/) - Generates time-sorted unique identifiers.
- [`ulid`](https://github.com/Maxxen/duckdb_ulid) - ULID data type for DuckDB. A ULID is similar to a UUID except that it also contains a timestamp component.
- [`webmacro`](https://query.farm/products/extensions/webmacro/) - Loads SQL macros from remote URLs.
- [`yardstick`](https://github.com/sidequery/yardstick) - Implements Measures in SQL paper as a DuckDB extension for centralized metric definitions / en embedded semantic layer.

### Other Extensions

- [duckdb_engine](https://github.com/Mause/duckdb_engine) - SQLAlchemy driver for DuckDB.
- [duckdb-extension-template-zig](https://github.com/rupurt/duckdb-extension-template-zig) - A Zig & Nix toolkit template for building extensions against multiple versions of DuckDB using Zig, C or C++.
- [duckdb-jfr-extension](https://github.com/ocadaruma/duckdb-jfr-extension) - DuckDB extension to read JFR (Java Flight Recorder) files directly.
- [duckdb_protobuf](https://github.com/0xcaff/duckdb_protobuf) - Plugin for querying encoded protobuf messages (both sequences and individual messages per file).
- [duckdb-pytables](https://github.com/MarkRoddy/duckdb-pytables) - DuckDB extension to allow running SQL on arbitrary data sources.
- [ERPL](https://erpl.io) - DuckDB SAP connector using RFC, ODP, or BICS.
- [Kùzu](https://github.com/kuzudb/kuzu/tree/master/extension/duckdb) - Scan DuckDB tables in Kùzu, an embeddable property graph database management system.
- [Lance](https://docs.lancedb.com/integrations/data/duckdb) - Integrate Lance (modern columnar data format for ML implemented in Rust) with DuckDB.
- [ODBC Scanner DuckDB Extension](https://github.com/rupurt/odbc-scanner-duckdb-extension) - DuckDB extension to read data directly from databases supporting the ODBC interface.
- [QDuckDB](https://gitlab.com/Oslandia/qgis/qduckdb) - Plugin for reading DuckDB spatial tables in QGIS software.
- [UC Catalog Extension](https://github.com/duckdb/uc_catalog) - Proof-of-concept extension combining the `delta` extension with Unity Catalog.
- [FlockMTL](https://github.com/dsg-polymtl/flockmtl) - Integrate language model (LLM) capabilities directly into your queries and workflows.
- [ERPL Web](https://github.com/DataZooDE/erpl-web) - ERPL Web is a DuckDB extension that connects API-based ecosystems via standard interfaces like OData, GraphQL, and REST.
- [quack-zig](https://github.com/mlafeldt/quack-zig) - The infamous DuckDB quack extension rewritten in C and built with Zig. Proof that you can develop DuckDB extensions without drowning in boilerplate.
- [DuckDB.ExtensionKit](https://github.com/Giorgi/DuckDB.ExtensionKit) - Build native DuckDB extensions in C#.
- [template-duckdb-extension-zig](https://github.com/habedi/template-duckdb-extension-zig): A template for developing DuckDB extensions in Zig using DuckDB's C API.
- [go-duckfs](https://github.com/firetiger-oss/go-duckfs) - A Go library that mounts `io/fs` file systems as DuckDB virtual file systems, sandboxing all I/O through the Go runtime.
- [duckdb-fxmacrodata](https://github.com/fxmacrodata/duckdb-fxmacrodata) - Rust extension with table functions that return FXMacroData's official-source macroeconomic releases and release calendars as typed rows, with the publication timestamp of each figure.
- [VGI](https://query.farm/vgi/) - Exposes external workers as DuckDB catalogs, tables and functions using Apache Arrow IPC.
- [Moraine](https://github.com/morainedb/moraine) - DuckLake catalog stored in object storage on SlateDB, no separate catalog database required; also adds column indexes.

### Extension Statistics

- [DuckDB Extension Radar](https://github.com/mehd-io/duckdb-extension-radar) - Repository that contains DuckDB extensions on GitHub. Refreshed daily.

## Tutorials

- [DBQuacks](https://dbquacks.com/tutorial/1) - An interactive SQL tutorial powered by DuckDB.
- [GeoSQL](https://geosql.dev) - Interactive spatial SQL problems powered by DuckDB-WASM, running entirely in the browser.
- [U.S. bank cohort analysis with DuckDB](https://github.com/anshuman-pandey/us-bank-data/blob/v0.2.0/notebooks/05_polars_duckdb_bank_data.ipynb) - A reproducible notebook using DuckDB to query bank financial Parquet, join institution identities, and check aggregates and null counts against Polars.
- [The Work Gym SQL practice](https://theworkgym.com/sql/) - Checked SQL exercises that run on DuckDB-WASM in the browser, from SELECT and joins to window functions; first unit free.
- [QueryCase](https://querycase.com) - SQL course taught through detective cases, with each query run and checked on DuckDB-WASM in the browser, plus a sandbox for querying your own CSV files. First rank free.
- [SQL Dojo](https://sqldojo.dev/) - Interactive SQL practice site that runs DuckDB-WASM in the browser, with exercises on real datasets from the first SELECT to window functions; first belt free.
- [Checking date coverage in Azure bills with DuckDB](https://github.com/bgwinanature/azure-bill-check/blob/5d1a29d343c6427582a05d633a22fa2ba4a51983/COVERAGE.md) - Use a left join, distinct dates and filtered aggregates to distinguish missing usage from a recorded zero, first in memory and then on a public CSV.
- [Keep Access export identifiers and empty notes intact in DuckDB](https://github.com/israeldi/flamingo-api-examples/blob/main/access-export-formats/duckdb.md) - A reproducible CSV import comparing DuckDB’s defaults with explicit text identifiers, fixed decimals, and quoted empty fields.
- [Keeping missing quotes with UNPIVOT in DuckDB](https://docs.feel.cash/developers-and-integrators/unpivot-missing-quotes) - Compare DuckDB’s simplified `UNPIVOT` with `UNPIVOT INCLUDE NULLS` to count missing prices and check the result against Polars.

## Media

### Talks

- [DuckLake - The SQL-Powered Lakehouse Format for the Rest of Us](https://www.youtube.com/watch?v=YQEUkFWa69o) - Hannes Mühleisen.
- [Introducing DuckLake](https://www.youtube.com/watch?v=zeonmOO9jm4) - Hannes Mühleisen and Mark Raasveldt.
- [DuckCon #6 playlist](https://www.youtube.com/playlist?list=PLzIMXBizEZjggaDzjPP542En2R5SV0WiZ)
- [DuckDB: Crunching data anywhere from laptops to servers @ GOTO Amsterdam 2024](https://www.youtube.com/watch?v=9Rdwh0rNaf0) - Gábor Szárnyas.
- [DuckDB – Overview and latest developments @ DuckCon #5](https://www.youtube.com/watch?v=xX6qnP2H5wk) - Hannes Mühleisen and Mark Raasveldt.
- [DuckCon #5 playlist](https://www.youtube.com/playlist?list=PLzIMXBizEZjhbacz4PWGuCUSxizmLei8Y)
- [DuckCon #4 playlist](https://www.youtube.com/playlist?list=PLzIMXBizEZjhZcTiEFZIAxPpB6RE9TmgC)
- [DuckCon #3 playlist](https://www.youtube.com/playlist?list=PLzIMXBizEZjhy6QG4Eqoe9k9NgBa-w67Y)
- [In-Process Analytical Data Management with DuckDB @ PyData Amsterdam](https://www.youtube.com/watch?v=5ddoZR6PYNU) - Hannes Mühleisen.
- [DuckDB: The Power of a Data Warehouse in your Python Process @ PyData Yerevan](https://www.youtube.com/watch?v=q_SKaOeRiOI) - Gábor Szárnyas.
- [DuckDB: Bringing analytical SQL directly to your Python shell @ EuroPython](https://www.youtube.com/watch?v=egN4TwVyJss) - Pedro Holanda.
- [DuckDB keynote @ Data + AI Summit 2023](https://www.youtube.com/watch?v=GaHWuQ_cBhA) - Hannes Mühleisen.
- [DuckDB: Bringing Analytical SQL Directly To Your Python Shell @ FOSDEM](https://www.youtube.com/watch?v=-rCZQHXSunc) - Pedro Holanda.
- [State of the Duck @ DuckCon #2](https://www.youtube.com/watch?v=rdnPkLSkoyU) - Hannes Mühleisen & Mark Raasveldt.
- [DuckDB Extensions @ DuckCon](https://www.youtube.com/watch?v=UKo_LQyLTko) - Pedro Holanda & Sam Ansmink.
- [Developing Systems in Academia: The Good, the Bad, and the not-so-Ugly Duckling @ CIDR](https://www.youtube.com/watch?v=dv4A2LIFG80) - Hannes Mühleisen.
- [DuckDB An Embeddable Analytical Database @ FOSDEM](https://www.youtube.com/watch?v=nPDomZQ8jI4) - Hannes Mühleisen.
- [DuckDB tutorials playlist by Learn Data with Mark](https://www.youtube.com/watch?v=fZj6kTwXN1U&list=PLw2SS5iImhEThtiGNPiNenOr2tVvLj6H7) - Mark Needham.
- [DuckDB tutorials playlist by MotherDuck](https://www.youtube.com/playlist?list=PLIYcNkSjh-0wlrFUE2VvQilLU2aBPns0K) - Mehdi Ouazza.
- [Nextflow and database uses: powering data engineering, exploring DuckDB, and beyond](https://youtu.be/GknH1u3NtGI?si=PKnF__cQJ_citMUi) - Edmund Miller.
- [Why should you care about DuckDB? @ Dublin DuckDB meetup](https://www.youtube.com/watch?v=q55UMyQapKA) - Mihai Bojin.
- [Exploring Monte Carlo Simulations With DuckDB @ Dublin DuckDB meetup](https://www.youtube.com/watch?v=oh0Y3MN2Tas) - James McNeill.
- [DuckDB and recommenders: A lightning fast synergy @ Dublin DuckDB meetup](https://www.youtube.com/watch?v=Y3aJe8MRKAI) - Khalil Muhammad.

### Podcasts

- [Developer Voices: Implementing Hardware-Friendly Databases](https://www.youtube.com/watch?v=pZV9FvdKmLc) - Hannes Mühleisen.
- [The Geek Narrator: DuckDB Internals](https://www.youtube.com/watch?v=f9QlkXW4H9A) - Mark Raasveldt.
- [Software Engineering Daily: DuckDB](https://softwareengineeringdaily.com/2022/03/18/duckdb-with-hannes-muleisen/) - Hannes Mühleisen.
- [Data Engineering Podcast: Move Your Database To The Data And Speed Up Your Analytics With DuckDB](https://www.dataengineeringpodcast.com/duckdb-in-process-olap-database-episode-270/) - Hannes Mühleisen.
- [The Analytics Engineering Podcast: The Personal Data Warehouse](https://www.youtube.com/watch?v=4aRdCfrNjMk) - Jordan Tigani.
- [DuckDB in Research](https://shows.acast.com/disseminate) - Series in Disseminate, the Computer Science Research Podcast, with host Jack Waudby.

### Blog Posts

- [Duck Takes Flight: Streaming Data in DuckDB](https://www.definite.app/blog/duck-takes-flight) - Adding concurrent read/write to DuckDB with Arrow Flight.
- [Modern Data Stack in a Box](https://duckdb.org/2022/10/12/modern-data-stack-in-a-box.html) -  Fast, free, and open-source Modern Data Stack deployed on a laptop using the combination of DuckDB, Meltano, dbt, and Apache Superset.
- [How to use DuckDB, Motherduck and Kestra for ETL](https://motherduck.com/blog/motherduck-kestra-etl-pipelines/) - How DuckDB can transform data, mask sensitive PII information, detect anomalies in event-driven workflows, and streamline reporting use cases.
- [DuckDB vs. MotherDuck — how do they compare](https://kestra.io/blogs/2023-07-28-duckdb-vs-motherduck) - What are the key differences between them, and when to choose each of these options.
- [Building DuckDB Extensions with Zig and Nix](https://rupurt.github.io/posts/building-duckdb-extensions-with-zig-and-nix) - For Nix users and Zig developers familiar with DuckDB looking to extend its capabilities with custom extensions.
- [Exploring StarCraft 2 data with Airflow, DuckDB and Streamlit](https://medium.com/data-engineer-things/exploring-starcraft-2-data-with-airflow-duckdb-and-streamlit-7c0ad79f9ca6) - Example project using DuckDB to persist API data, but also explains how to use DuckDB as a versatile data manipulation tool in data wrangling scripts.
- [DuckDB: The Rising Star in the Big Data Landscape](https://mihaibojin.medium.com/duckdb-the-big-data-rising-star-71916f953f18)
- [DuckDB Doesn't Need Data To Be a Database](https://www.nikolasgoebel.com/2024/05/28/duckdb-doesnt-need-data) - How DuckDB can provide a view over data stored in S3.
- [Securing DuckDB, Improving Startup Time, and Working Offline](https://blog.colinbreck.com/securing-duckdb-improving-startup-time-and-working-offline/) - How to set up DuckDB and how to work with extensions in an offline (and potentially sensitive) environment.
- [Datalore 2025.2 Is Out With Report Tabs, Extended DuckDB Support, and Snowflake Key Pair Authentication](https://blog.jetbrains.com/datalore/2025/04/17/datalore-2025-2-is-out-with-report-tabs-extended-duckdb-support-and-snowflake-key-pair-authentication-2/) - Improved DuckDB support in JetBrains' Datalore collaborative data science platform
- [Using DuckDB WASM + Cloudflare R2 to host and query big data (for almost free)](https://andrewpwheeler.com/2025/06/29/using-duckdb-wasm-cloudflare-r2-to-host-and-query-big-data-for-almost-free/) - Demo of using Cloudflare R2 hosting and a WASM DuckDB application to store and query data
- [SwanLake](https://www.wangfenjin.com/posts/swanlake-en/) - An Arrow Flight SQL Datalake Service Built on DuckDB + DuckLake
- [DuckDB-Wasm on a Plain Static Host — Without Breaking AdSense](https://csvtodashboard.com/duckdb-wasm-static-host) - Why a static site ships the single-threaded build: SharedArrayBuffer, COOP/COEP, and the cross-origin isolation tradeoff.
- [Building duckdb-pst](https://intellekt.fyi/2026/02/03/the-data-warehouse-in-your-email-archive-teaching-duckdb-to-speak-outlook/) - How to go from 0 to a production-ready DuckDB extension for Outlook PSTs, including table functions, MAPI schema serialization, projection/statistics pushdown, concurrent planning, and late materialization.
- [How to Query Reservoir's Hyperliquid Data](https://hydromancer.xyz/blog/exploring-reservoir) - Using DuckDB's httpfs extension and `read_parquet` to query Hyperliquid fills, candles and order book snapshots stored as Parquet in a requester-pays S3 bucket, pulling only the columns and time ranges a query needs.
- [DuckDB Explained: When a Database on Your Laptop Beats SQLite, Polars and BigQuery](https://www.alekseialeinikov.com/en/blog/topics/data/duckdb-explained-vs-sqlite-polars-bigquery) - Reproducible benchmark of DuckDB against SQLite, pandas and Polars on 11.2 million NYC taxi trips, where it replaces a warehouse and where it does not, with notes on DuckDB 2.0.
- [Five DuckDB recipes for market data CSV exports](https://sifting.io/blog/duckdb-market-data-csv-five-sql-recipes) - DuckDB 1.x SQL examples using a synthetic CSV to check coverage and timestamp gaps, build UTC daily bars, and calculate close returns and rolling means.
- [DuckDB 2.0: "Relations no longer have fetchone()" and the other errors, with fixes](https://cybernative.ai/guides/duckdb-2-0-relations-no-longer-have-fetchone/) - Python errors DuckDB 2.0.0 prints for calls removed from relations and `execute()` results, replacements run on 1.4.5, 1.5.6 and 2.0.0, and whether dlt, ibis, narwhals, sqlglot and marimo have a release that fixes those calls (source read).
- [An AI agent proposes, a person merges: a data fix with QoD](https://blog.starlake.ai/agent-writes-on-a-branch) - An agent works through MCP on a DuckLake lakehouse queried by DuckDB nodes. The server refuses its writes on main, so it fixes a table on a zero-copy branch, and a person reviews a cell-level conflict and merges. Includes an Apache-2.0 runnable demo.

### Books

- [DuckDB in Action](https://www.manning.com/books/duckdb-in-action) - DuckDB in Action will show you how to quickly get your hands dirty with DuckDB.
- [Getting Started with DuckDB](https://www.packtpub.com/en-us/product/getting-started-with-duckdb-9781803241005) - A practical guide for accelerating your data science, data analytics, and data engineering workflows.
- [Local-First Analytics](https://hikmahtechnologies.com/book/) - Building an analytics stack on one machine with DuckDB, Parquet and Arrow: performance, partitioning, data quality and orchestration, with runnable code. Chapter one is free to read online.

## Contribute

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

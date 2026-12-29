# NiFi Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A **NiFi cookbook** for visual dataflow, ingestion, and feed-to-PostGIS pipelines. Patterns are drawn from the ZQM fleet's NiFi 2.12.0 installs (HTTPS port 8443) on Node-1 and Node-3 (as of Oct 2026; verify against the current fleet), including the service-deployment differences between nodes and the localhost-only probe rule. It is intended for Data engineers who build ingestion flows visually and need them running as services. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Repository role and status

**Status:** Active, public — first pattern pass written (design-only, gate 1 target; runtime validation pending).

**What this repository is:** NiFi patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently and has no GitHub Actions workflow. Its local layout test checks that documented example paths and repository files exist; it does not validate NiFi flow execution, processor configuration, service deployment, or PostGIS integration.

## Who this is for

Data engineers who build ingestion flows visually and need them running as services.

## Prerequisites

- NiFi 2.12.0
- Java 21 runtime
- PostGIS-backed Postgres for the feed pass

## Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-first-flow](examples/01-first-flow/README.md) | Written (design-only) | Building a first flow: processors, connections, and queues |
| 02 | [02-processors](examples/02-processors/README.md) | Written (design-only) | Common processors for files, HTTP, and databases |
| 03 | [03-feed-to-postgis](examples/03-feed-to-postgis/README.md) | Written (design-only) | A feed-to-PostGIS flow, as run on the fleet |
| 04 | [04-service-deploy](examples/04-service-deploy/README.md) | Written (design-only) | Running NiFi as a Windows service, including the NSSM-direct-JVM route where the bootstrap is unusable |

## Repository layout

```text
nifi-cookbook/
├── examples/          # pattern passes, landing in follow-up work
├── README.md
└── LICENSE
```

## Roadmap

- First pattern pass: the first two table rows
- Second pass: the remaining rows, from fleet-verified setups

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## More from this series

- [prefect-cookbook](https://github.com/ZQM-Computing/prefect-cookbook) — Workflow orchestration, schedules, and deployments
- [dlt-cookbook](https://github.com/ZQM-Computing/dlt-cookbook) — ELT pipelines from Python into Postgres and DuckDB
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

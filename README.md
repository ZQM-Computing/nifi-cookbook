# NiFi Cookbook — design processor-based ingestion and dataflow pipelines

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **NiFi cookbook** for visual dataflow, ingestion, and feed-to-PostGIS pipelines. Patterns are drawn from the ZQM fleet's NiFi 2.12.0 installs (HTTPS port 8443) on Node-1 and Node-3 (as of Oct 2026; verify against the current fleet), including the service-deployment differences between nodes and the localhost-only probe rule. It is intended for Data engineers who build ingestion flows visually and need them running as services. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — first pattern pass written (design-only, gate 1 target; runtime validation pending).

**What this repository is:** NiFi patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently and has no GitHub Actions workflow. Its local layout test checks that documented example paths and repository files exist; it does not validate NiFi flow execution, processor configuration, service deployment, or PostGIS integration.

## Who this is for

Data engineers who build ingestion flows visually and need them running as services.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- NiFi 2.12.0
- Java 21 runtime
- PostGIS-backed Postgres for the feed pass

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

All four patterns are explicitly design-only. Pattern 01 describes a UI-built GenerateFlowFile → LogAttribute flow, but its processor property spellings and UI behavior still require validation against NiFi 2.12.0. The repository has no GitHub Actions workflow; its local layout test checks that documented paths/files exist and does not run NiFi. Review [pattern 01](examples/01-first-flow/README.md) as a build sheet only. Do not treat the steps or expected queue/provenance behavior as an observed run. No executable quickstart is certified.

## Examples / Patterns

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

## Validation

The repository has no GitHub Actions workflow. Its local layout test checks documented example paths and repository files only; it does not launch NiFi, validate processor properties, exercise queue back-pressure, inspect provenance events, deploy Windows services, or test PostGIS integration. Pattern 01's property names and relationship handling remain to confirm against a live NiFi 2.12.0 UI. Treat all patterns as design-only until runtime evidence is recorded.

## Coordinate reference systems and spatial semantics

The first flow pattern creates a synthetic FlowFile text value and logs attributes; it does not process spatial data. No CRS, axis order, or units apply to that pattern. Future feed-to-PostGIS patterns must document source geometry semantics, CRS/SRID, coordinate order, units, transformations, and data-quality checks before claiming spatial ingestion.

## Data provenance and licensing

Pattern 01's sample FlowFile content is synthetic and intended to demonstrate processor/queue behavior, not a real feed. Future ingestion flows must preserve source/provider, retrieval timestamp, source license, schema version, and transformation lineage. Repository code and examples are MIT-licensed; Apache NiFi, processors, drivers, and datasets retain their own terms.

## Performance and operational limits

No runtime throughput, queue sizing, back-pressure, flowfile repository, content repository, provenance retention, or processor concurrency measurements are established. The documented 60-second schedule is a teaching configuration, not a capacity recommendation. Test with representative record sizes, queue thresholds, persistence settings, and failure/restart scenarios before deployment.

## Security

NiFi's UI and API must be protected by the target deployment's authentication, authorization, TLS, and network controls. Use dedicated service identities, least-privilege processor/database access, and managed credentials. Never embed admin credentials in flow definitions or runbooks. Review provenance/log output for sensitive attributes and ensure flowfile content repositories and backups have appropriate access controls. The localhost probe rule in the existing pattern is a host-header behavior note, not an authorization control.

## Relationships

- **Workflow orchestration:** [Prefect cookbook](https://github.com/ZQM-Computing/prefect-cookbook) documents code-first orchestration; it is an alternative/complementary pattern, not a dependency.
- **ELT destinations:** [dlt cookbook](https://github.com/ZQM-Computing/dlt-cookbook) and [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) cover downstream loading and storage; no validated data flow links them here.
- **Message integration:** [Mosquitto cookbook](https://github.com/ZQM-Computing/mosquitto-cookbook) documents MQTT; integration remains a separate pattern.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### More from this series

- [prefect-cookbook](https://github.com/ZQM-Computing/prefect-cookbook) — Workflow orchestration, schedules, and deployments
- [dlt-cookbook](https://github.com/ZQM-Computing/dlt-cookbook) — ELT pipelines from Python into Postgres and DuckDB
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

## Maintenance

Maintained independently by ZQM Computing. The documented target is NiFi 2.12.0 with Java 21; fleet service deployment notes are historical and should be rechecked on the target host. There is no Actions workflow. Keep processor property names, deployment behavior, and PostGIS integration marked design-only until verified on the exact runtime.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). NiFi, processors, drivers, and datasets retain their own terms.

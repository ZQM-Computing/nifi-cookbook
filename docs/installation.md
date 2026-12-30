# Installation and runtime prerequisites

## Current scope

All four patterns are design-only; this repository has no CI workflow or runtime-validated quickstart. The README describes Apache NiFi 2.12.0 and Java 21. PostGIS is needed only for the feed-to-database pattern.

## Install Java and NiFi

Install a Java 21 runtime from a trusted OS/vendor package source and verify:

```bash
java -version
```

Obtain Apache NiFi 2.12.0 from the official [Apache NiFi downloads and documentation](https://nifi.apache.org/download/). Verify the archive/checksum and follow the release-specific installation instructions. Do not run the service with broad network exposure or default credentials. Configure HTTPS, authentication, authorization, sensitive-property encryption, and a private bind address before loading real flows.

## Optional PostGIS integration

The feed-to-PostGIS pattern requires a PostgreSQL/PostGIS target and a JDBC driver compatible with the chosen NiFi release. The cookbook does not yet pin the database or driver versions or validate the processor property names. Use a disposable database and synthetic input only.

**Status: Java/NiFi prerequisites documented; no runtime service or flow validation claimed.**

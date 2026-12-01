<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Extract Text, Metadata & OCR from PDF, DOCX & More in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-tika/actions/workflows/test.yml"><img src="https://github.com/Query-farm/vgi-tika/actions/workflows/test.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-tika/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-tika?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/tika/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-tika</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings [Apache Tika](https://tika.apache.org/)
into DuckDB/SQL: extract **text, metadata, language, and OCR** from PDF, DOCX, PPTX,
XLSX, HTML, EML/MSG, RTF, ODF, and images — all as SQL table and scalar functions.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/tika/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'tika' AS tika (
  TYPE vgi,
  LOCATION 'oci://ghcr.io/query-farm/vgi-tika:0.5.0'
);

-- Extract the plain-text body and detected media type from a single
-- document.
SELECT content, mime FROM tika.main.extract_text('A plain-text body.'::BLOB);

-- Read a document's media type and page count without extracting its body
-- text.
SELECT mime, n_pages FROM tika.main.metadata('Some document bytes.'::BLOB);

-- Detect the media (MIME) type of a document from its raw bytes.
SELECT tika.main.detect_mime('Plain text.'::BLOB);
```

## Documentation

- **[Orchard: Extract Text, Metadata & OCR from PDF, DOCX & More](https://query.farm/products/orchard/connectors/tika/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/tika/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make test        # JUnit (./gradlew test) + SQL E2E
make test-unit   # JUnit only
make test-sql    # fat JAR + regenerate fixtures + haybarn-unittest over test/sql/*
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

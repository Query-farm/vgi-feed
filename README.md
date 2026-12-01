<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Parse RSS, Atom & JSON Feeds into Rows in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-feed/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-feed/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-feed/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-feed?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/feed/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-feed</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker, written in **Go**, that fetches and parses
**RSS**, **Atom**, and **JSON Feed** documents into DuckDB/SQL rows. The feed
format is auto-detected. Input may be an **http(s) URL** (fetched over HTTP) or a
**raw feed document** supplied inline (RSS/Atom XML or JSON Feed text).

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/feed/">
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

ATTACH 'feed' AS feed (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-feed'
);

-- Browse every feed in the registry with its URL, format, and topic.
SELECT name, url, feed_type, category
FROM feed.main.feed_registry
ORDER BY name;

-- Find the feed URLs published in JSON Feed format.
SELECT name, url
FROM feed.main.feed_registry
WHERE feed_type = 'json'
ORDER BY name;

-- Fetch a public RSS URL over HTTP and return its first 25 entries in feed
-- order (requires network access).
SELECT title, link, published
FROM feed.main.feed_items(
  'https://hnrss.org/frontpage',
  timeout_ms := 5000,
  max_items := 25
)
ORDER BY seq;
```

## Documentation

- **[Orchard: Parse RSS, Atom & JSON Feeds into Rows](https://query.farm/products/orchard/connectors/feed/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/feed/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make build        # builds vgi-feed-worker + mockserver
make test-unit    # Go unit/integration tests (in-process httptest feed server)
make test-sql     # haybarn SQL end-to-end against a local mock feed server
make test         # both
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

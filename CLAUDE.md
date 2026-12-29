# CLAUDE.md

Guidance for Claude Code working in this repository.

## Project Overview

Personal website and blog for Tom Slee: Quarto source on `main`, published to GitHub Pages from the **`gh-pages` branch**.

## Publishing (CRITICAL)

Rendered HTML lives **only** on `gh-pages`; there is no CI/CD, and pushing `main` does not publish anything. `quarto publish gh-pages` renders to `_site/` (honouring `freeze: auto`, so unchanged pages are not re-executed) and pushes the output to `gh-pages` through a git worktree.

1. Work on a feature branch whenever adding or substantially changing content, never directly on `main`
2. Land the source changes on `main`
3. Run `quarto publish gh-pages`
4. Commit to `main` the source (`<area>/<slug>/index.qmd`) and its `_freeze/<area>/<slug>/` results. Without `_freeze/`, the next render re-executes all code and re-queries the databases

Do not push `main` or run `quarto publish` without explicit user confirmation. Never commit rendered HTML to `main` (`docs/` and `_site/` are gitignored).

## Content Areas

- `posts/` — archive of blog posts from 2005–2021. Do not add new posts here.
- `essays/` — curated essays, one date-prefixed directory each (`YYYY-MM-slug/index.qmd`).
- `uncertainties/` — working documents and data explorations, same convention.
- **Do not use `draft: true` while developing**: in Quarto 1.8 it suppresses HTML rendering entirely, leaving an empty stub. To hide a page from the listings, add it to the `!` exclude list in `_quarto.yml`, and remove the exclusion when it is ready to publish.

## Ridehail Data

The interactive Toronto ridehail dashboard is a **separate site** (https://tomslee.github.io/ridehail-toronto/, from the ridehail-toronto repo), not a page here. Pages in this repo that query the data directly open the databases in `~/src/ridehail-toronto/duckdb/` read-only:

| Database | Contents |
|---|---|
| `toronto_opendata.duckdb` | City of Toronto open data: `trips` (aggregated OD-zone by hour/ward), `summary_stats` (daily fleet metrics), `operating_hours` (per-vehicle hourly stats) |
| `toronto.duckdb` | Full FOIA dataset — 123M raw trip records (8.2 GB, slow to query) |

```r
db_path <- file.path(Sys.getenv("HOME"), "src/ridehail-toronto/duckdb/toronto_opendata.duckdb")
con <- DBI::dbConnect(duckdb::duckdb(), dbdir = db_path, read_only = TRUE)
# operating_hours globs Parquet by a relative path: point DuckDB at the database's directory first
DBI::dbExecute(con, sprintf("SET file_search_path = '%s'", dirname(db_path)))
# ... queries ...
DBI::dbDisconnect(con)
```

Use `library()` directly for R packages (`duckdb`, `dplyr`, `ggplot2`, `lubridate`, `scales` are installed).

## Front Matter for an `uncertainties/` Page

```yaml
---
title: "Page title"
author: "Tom Slee"
date: last-modified
date-format: long
published-title: Last updated
categories:
  - Uncertainties
  - Ridehail
description: >
    One-sentence description shown in the grid listing.
toc: true
toc-title: Contents
number-sections: true
callout-appearance: simple
image: some-preview-image.png
format:
  html:
    title-block-banner: DarkCyan
---
```

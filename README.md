# US Retail Avocado Prices & Sales Volume Weekly Time-Series Dataset

> Weekly US regional retail prices and unit volumes for conventional and organic avocados — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-18,249-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`18,249` total rows, `0.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/us-retail-avocado-prices-volume-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `avocado.parquet` | 18,249 | 0.60 MB | [Download Parquet](https://github.com/open-data-benchmarks/us-retail-avocado-prices-volume |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `avocado.parquet` | 18,249 | 0.60 MB | column00, Date, AveragePrice, Total Volume, 4046 |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/us-retail-avocado-prices-volume-dataset/releases/download/v2026.12/avocado.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("avocado.parquet")
```

## Schema Preview (`avocado.parquet`)

| Column | Parquet Type |
| --- | --- |
| `column00` | `VARCHAR` |
| `Date` | `VARCHAR` |
| `AveragePrice` | `VARCHAR` |
| `Total Volume` | `VARCHAR` |
| `4046` | `VARCHAR` |
| `4225` | `VARCHAR` |
| `4770` | `VARCHAR` |
| `Total Bags` | `VARCHAR` |
| `Small Bags` | `VARCHAR` |
| `Large Bags` | `VARCHAR` |
| `XLarge Bags` | `VARCHAR` |
| `type` | `VARCHAR` |
| `year` | `VARCHAR` |
| `region` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-avocado-d&utm_source=github&utm_medium=dataset&utm_campaign=us-retail-avocado-prices-volume-dataset) for structured `ecommerce` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset neuromusic/avocado-prices and original public platform records) and enriched with reproducible refresh tooling._

# E-Commerce Electronics Store User Clickstream & Purchase Events Dataset

> Large-scale e-commerce product views, add-to-cart, and purchase funnel events across electronics SKUs — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-885,129-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`885,129` total rows, `16.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/ecommerce-electronics-user-events-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `events.parquet` | 885,129 | 16.89 MB | [Download Parquet](https://github.com/everyinfra/ecommerce-electronics-user-events-dataset |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `events.parquet` | 885,129 | 16.89 MB | event_time, event_type, product_id, category_id, category_code |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/ecommerce-electronics-user-events-dataset/releases/download/v2026.12/events.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("events.parquet")
```

## Schema Preview (`events.parquet`)

| Column | Parquet Type |
| --- | --- |
| `event_time` | `VARCHAR` |
| `event_type` | `VARCHAR` |
| `product_id` | `VARCHAR` |
| `category_id` | `VARCHAR` |
| `category_code` | `VARCHAR` |
| `brand` | `VARCHAR` |
| `price` | `VARCHAR` |
| `user_id` | `VARCHAR` |
| `user_session` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Stream live electronics SKU prices, ratings, and seller catalogs across Amazon, BestBuy & Shopee.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-ecelec-a&utm_source=github&utm_medium=dataset&utm_campaign=ecommerce-electronics-user-events-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mkechinov/ecommerce-events-history-in-electronics-store and original public platform records) and enriched with reproducible refresh tooling._

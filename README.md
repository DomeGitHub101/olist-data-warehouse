# Olist E-Commerce Data Warehouse (`olist-data-warehouse`)

[![CI](https://github.com/DomeGitHub101/olist-data-warehouse/actions/workflows/ci.yml/badge.svg)](https://github.com/DomeGitHub101/olist-data-warehouse/actions/workflows/ci.yml)

A containerized, end-to-end ELT data warehouse built on the Brazilian E-Commerce (**Olist**) dataset. It ingests 9 raw CSV tables into **PostgreSQL 16**, transforms them into a tested **star schema** and monthly KPI mart with **dbt**, and orchestrates daily runs with **Apache Airflow**.

---

## Problem Statement

Raw e-commerce exports like the Olist dataset are normalized across 9 separate CSV files and suffer from real-world data issues: `customer_id` changes on every order, reviews can span multiple orders, geolocation coordinates contain outliers outside Brazil, and product categories are in Portuguese with missing translations.

`olist-data-warehouse` solves this with a reproducible, analytics-ready ELT pipeline featuring:
- **Transactional raw ingestion** (`scripts/load_raw.py`) loading all 9 CSVs as-is into `raw` (`TEXT` columns) for full auditability and clean full refreshes.
- **Layered dbt transformations** (`raw` → `staging` → `intermediate` → `marts`) modeling a Kimball-style star schema and monthly reporting KPIs.
- **Multi-layer testing** combining `pytest` (unit + Postgres integration), dbt generic/singular/unit tests, and **GitHub Actions CI**.
- **Containerized orchestration** via **Apache Airflow** (`olist_pipeline` DAG) running as an optional Docker Compose profile alongside PostgreSQL 16.

---

## Architecture

```mermaid
flowchart LR
    CSV["9 Olist CSVs (data/raw/)"] -->|"scripts/load_raw.py"| Raw["Postgres 16: raw (TEXT)"]
    Raw -->|"dbt staging (views)"| Stg["Postgres 16: staging (9 models)"]
    Stg -->|"dbt intermediate"| Int["Postgres 16: intermediate (rollups)"]
    Int -->|"dbt marts"| Facts["marts: fct_orders & fct_order_items"]
    Stg -->|"dbt marts"| Dims["marts: dim_customers, dim_products, dim_sellers, dim_date"]
    Facts -->|"dbt marts"| KPI["marts: mart_monthly_sales"]
    Airflow["Apache Airflow (olist_pipeline DAG)"] -.->|"1. load_raw"| Raw
    Airflow -.->|"2. dbt build staging/int"| Int
    Airflow -.->|"3. dbt build marts"| KPI
```

| Schema | Layer | Contents |
| :--- | :--- | :--- |
| `raw` | Bronze | 9 Olist CSVs loaded unchanged (`TEXT` columns), full refresh on each run. |
| `staging` | Silver (Views) | 1:1 cleaned views with typed/renamed columns; geolocation deduplicated to 1 row per Brazilian zip prefix. |
| `intermediate` | Silver (Rollups) | Per-order aggregations for items (`int_order_items_aggregated`), payments (`int_order_payments_aggregated`), and latest review (`int_order_reviews_latest`). |
| `marts` | Gold (Star Schema) | `fct_orders`, `fct_order_items`, `dim_customers`, `dim_products`, `dim_sellers`, `dim_date`, and `mart_monthly_sales`. |

---

## Data Model

```mermaid
erDiagram
    DIM_CUSTOMERS {
        text customer_unique_id PK
        int order_count
        numeric lifetime_value
        text customer_type
    }

    DIM_PRODUCTS {
        text product_id PK
        text category_name_english
    }

    DIM_SELLERS {
        text seller_id PK
    }

    DIM_DATE {
        date date_day PK
    }

    FCT_ORDERS {
        text order_id PK
        text customer_unique_id FK
        date purchase_date FK
        numeric order_value
        int review_score
        boolean is_late_delivery
    }

    FCT_ORDER_ITEMS {
        text order_item_key PK
        text product_id FK
        text seller_id FK
        text customer_unique_id FK
        date purchase_date FK
        numeric total_value
    }

    MART_MONTHLY_SALES {
        date month PK
        numeric gmv
        int orders
        int customers
        numeric aov
        numeric avg_review_score
        numeric late_delivery_rate
    }

    DIM_CUSTOMERS ||--o{ FCT_ORDERS : "places"
    DIM_DATE ||--o{ FCT_ORDERS : "purchased on"
    DIM_CUSTOMERS ||--o{ FCT_ORDER_ITEMS : "buys"
    DIM_PRODUCTS ||--o{ FCT_ORDER_ITEMS : "sold in"
    DIM_SELLERS ||--o{ FCT_ORDER_ITEMS : "fulfills"
    DIM_DATE ||--o{ FCT_ORDER_ITEMS : "purchased on"
    FCT_ORDERS }o--|| MART_MONTHLY_SALES : "aggregates monthly"
```

### Mart Grains
- **`fct_orders`**: One row per order, with item/freight/payment totals, latest review score, delivery days, and `is_late_delivery` flag.
- **`fct_order_items`**: One row per order line item (the sales grain).
- **`dim_customers`**: One row per real customer (`customer_unique_id`), tracking order count, lifetime value, and `one-time` vs `repeat` classification.
- **`mart_monthly_sales`**: Monthly reporting KPIs — GMV, orders, active customers, AOV, average review score, and late-delivery rate.

---

## Quickstart

### Requirements
- Docker & Docker Compose
- Python 3.12+
- [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (place the 9 CSV files in `data/raw/`)

### 1. Local Warehouse & dbt Run

```bash
cp .env.example .env                # set POSTGRES_PASSWORD (and optional AIRFLOW_PORT)
docker compose up -d --wait         # starts PostgreSQL 16 on 127.0.0.1:5433

python -m venv .venv
.venv/Scripts/activate              # Windows; use `source .venv/bin/activate` on macOS/Linux
pip install -r requirements-dev.txt

python scripts/load_raw.py          # CSV -> raw schema
python scripts/run_dbt.py build     # build all dbt models and run all tests
```

> `scripts/run_dbt.py` loads `.env` automatically and forwards any dbt arguments (e.g. `python scripts/run_dbt.py build --select marts` or `python scripts/run_dbt.py docs generate`).

### 2. Orchestration with Apache Airflow

```bash
docker compose --profile airflow up -d --build
```

Open `http://localhost:8080` (or the port configured in `AIRFLOW_PORT` in `.env`) and sign in as `admin` using the generated password:

```bash
docker compose exec airflow cat /opt/airflow/standalone_admin_password.txt
```

Unpause `olist_pipeline` to trigger the full DAG (`load_raw` → `dbt_build_staging` → `dbt_build_marts`), or run it once without the scheduler:

```bash
docker compose --profile airflow run --rm airflow airflow dags test olist_pipeline
```

---

## Project Structure

```text
olist-data-warehouse/
├── .github/workflows/ci.yml   # GitHub Actions CI (pytest + Postgres 16 service + dbt parse)
├── airflow/
│   ├── Dockerfile             # Airflow image with isolated virtualenv for dbt & loader
│   └── dags/olist_pipeline.py # Daily ELT DAG (load_raw -> dbt staging/int -> dbt marts)
├── dbt/
│   ├── macros/                # Custom schema naming macro
│   ├── models/
│   │   ├── staging/           # 9 cleaned, typed source views + _sources.yml / _staging.yml
│   │   ├── intermediate/      # Order-level items, payments, and latest review rollups
│   │   └── marts/             # Star schema facts, dimensions, and mart_monthly_sales
│   └── tests/                 # Custom generic (non_negative) & singular SQL assertions
├── scripts/
│   ├── load_raw.py            # Transactional CSV-to-Postgres raw loader
│   └── run_dbt.py             # .env-aware dbt runner (with UTF-8 output for Windows)
├── tests/
│   └── test_load_raw.py       # Unit & Postgres integration tests for raw ingestion
├── data/raw/                  # Local Olist CSV files (gitignored)
└── compose.yaml               # PostgreSQL 16 (256MB shm_size) + optional Airflow profile
```

---

## Data Quality & Testing

Quality is enforced across both ingestion and transformation layers:

- **`pytest` (`tests/test_load_raw.py`)**: Unit tests for CSV header validation (BOM, empty, duplicate columns) plus an integration test verifying full-refresh loads, quoted commas, and `NULL` preservation against PostgreSQL.
- **dbt Generic Tests**: `unique`, `not_null`, `relationships`, `accepted_values`, and a custom `non_negative` generic test (`dbt/tests/generic/non_negative.sql`) on monetary fields.
- **dbt Singular Tests (`dbt/tests/`)**:
  - `assert_order_approved_after_purchase.sql` — timestamp ordering integrity
  - `assert_order_items_not_lost.sql` — row preservation across joins
  - `assert_payments_reconcile_with_items.sql` — payment vs. item+freight reconciliation
- **dbt Unit Test**: Validates payment aggregation logic in `int_order_payments_aggregated`.
- **GitHub Actions CI (`.github/workflows/ci.yml`)**: Runs `pytest` against a live PostgreSQL service container and parses the dbt project on every push to `main` and pull request.

```bash
pytest
python scripts/run_dbt.py build
```

---

## Known Data Quirks

- **Multi-order & multi-review mappings**: One review can cover multiple orders, and one order can receive multiple reviews. `int_order_reviews_latest` retains the latest review per order.
- **Missing English category translations**: Two product categories lack English translations and 610 products have no category; `dim_products` falls back to the Portuguese name, then `'unknown'`.
- **Payment vs. item/freight discrepancies**: ~0.25% of orders have slight payment differences (mostly installment interest); the reconciliation singular test allows up to a 1% tolerance.
- **Out-of-bounds geolocation coordinates**: Points falling outside Brazil's bounding box are filtered out before averaging coordinates per zip prefix.

---

## Screenshots

### dbt Lineage Graph (`raw` → `staging` → `intermediate` → `marts` + Tests)
Full end-to-end lineage across all 9 raw sources, 19 dbt models, singular SQL assertions, and unit tests:

![dbt Lineage Graph](docs/images/dbt-lineage.png)

### Apache Airflow Pipeline Run (`olist_pipeline`)
End-to-end DAG execution (`load_raw` → `dbt_build_staging` → `dbt_build_marts`) completing with all tasks in `success`:

![Airflow DAG Run Success](docs/images/airflow-dag.png)

---

## Roadmap

- [ ] Add sample BI dashboard (Metabase / Superset) connected to `marts.mart_monthly_sales` and `marts.fct_orders`.
- [ ] Add incremental materialization strategy for `fct_orders` and `fct_order_items`.
- [ ] Add sample subset fixture so full `dbt build` data tests can execute directly inside GitHub Actions CI.
- [ ] Publish dbt docs site to GitHub Pages.

---

## สรุปโปรเจกต์ภาษาไทย

**`olist-data-warehouse`** คือโปรเจกต์ Data Engineering แบบ **ELT Data Warehouse** ครบวงจรบนชุดข้อมูล E-Commerce ของประเทศบราซิล (**Olist**) ตั้งแต่การนำเข้าข้อมูลดิบ การสร้าง Star Schema ไปจนถึงการรันอัตโนมัติและการทดสอบข้อมูล โดยมีองค์ประกอบหลักดังนี้:

- **Ingestion (`scripts/load_raw.py`):** นำเข้าไฟล์ CSV ดิบทั้ง 9 ตารางลง **PostgreSQL 16** (schema `raw` แบบ `TEXT` ทั้งหมด) พร้อม unit test และ integration test ด้วย `pytest`
- **Transformation (`dbt/`):** แปลงข้อมูลเป็น 3 เลเยอร์ ได้แก่ `staging` (ทำความสะอาดและกำหนดชนิดข้อมูล), `intermediate` (รวมยอดรายการสินค้า การชำระเงิน และรีวิวล่าสุดระดับออเดอร์), และ `marts` (Star Schema: `fct_orders`, `fct_order_items`, `dim_customers`, `dim_products`, `dim_sellers`, `dim_date` รวมถึงตาราง KPI รายเดือน `mart_monthly_sales`)
- **Data Quality & CI (`dbt/tests/`, `.github/`):** ทดสอบความถูกต้องของข้อมูลครบทั้ง Generic Tests, Custom `non_negative` Test, Singular SQL Tests (เช็กเวลาอนุมัติออเดอร์, จำนวนแถว และยอดชำระเงิน), dbt Unit Test พร้อมรันอัตโนมัติบน **GitHub Actions CI**
- **Orchestration (`airflow/`, `compose.yaml`):** จัดตารางและควบคุมการทำงานของ Pipeline (`load_raw` → `dbt staging/intermediate` → `dbt marts`) ด้วย **Apache Airflow** บน Docker Compose

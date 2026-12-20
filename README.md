> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# StoreSense: Retail Data Warehouse & Market Basket Analysis

DMDW (Data Mining & Data Warehousing) course project, KIIT.

StoreSense builds a star-schema data warehouse from the Instacart grocery dataset and mines it to answer:
- which products are purchased together (Apriori and FP-Growth)
- which customer segments exist (K-Means segmentation)
- when and what people buy (OLAP)

The results are presented in a Streamlit dashboard.

The complete project brief is available in [docs/PROJECT_BRIEF.md](docs/PROJECT_BRIEF.md).
Team workflow for this repo is described in [CONTRIBUTING.md](CONTRIBUTING.md).

```
Raw CSVs ──► ETL (Python) ──► DuckDB warehouse (star schema)
                                   │
          ┌────────────────────────┼─────────────────────────┐
          ▼                        ▼                         ▼
   OLAP queries            Association rules           Segmentation
 (ROLLUP / CUBE)          (Apriori vs FP-Growth)       (K-Means, RFM)
          └────────────────────────┼─────────────────────────┘
                                   ▼
                        Streamlit dashboard
```

## Team

| # | Role | Member | GitHub |
|---|---|---|---|
| 1 | Data & ETL Lead | Manish Sarkar | [@maxlovesher](https://github.com/maxlovesher) |
| 2 | Warehouse & OLAP | Kavya Agarwal | [@Kavya-025](https://github.com/Kavya-025) |
| 3 | Association Rules | Kartik Biswal | [@KB-0141](https://github.com/KB-0141) |
| 4 | Customer Segmentation | Manish Dey | [@foresto-dreamer](https://github.com/foresto-dreamer) |
| 5 | Reorder Prediction & Evaluation | Animesh Prakash | [@DIO4699](https://github.com/DIO4699) |
| 6 | Dashboard & Integration | Rohit Gupta | [@rohitguptanit7070-lab](https://github.com/rohitguptanit7070-lab) |

## 1. Setup

Python 3.11 or newer is required.

```bash
git clone https://github.com/maxlovesher/StoreSense.git
cd StoreSense
python -m venv .venv
```

Activate the environment:
- Windows: `.venv\Scripts\activate`
- macOS / Linux: `source .venv/bin/activate`

Next, install the dependencies:

```bash
pip install -r requirements.txt
pip install -e .
```

Run the second command once. It allows any script to import the shared helpers in `common/`, regardless of the directory it is run from.

## 2. Get the data

The dataset is **Instacart Market Basket Analysis** on Kaggle. It is roughly 700 MB unzipped and is **not** included in this repo.

1. Sign in to Kaggle, open the [competition data page](https://www.kaggle.com/competitions/instacart-market-basket-analysis/data), and accept the competition rules. You need to do this once with your own account; otherwise, the download will be refused.
2. Download the files using either method:
   - the **Download All** button on that page, or
   - the Kaggle CLI (`pip install kaggle`, with your API token in `~/.kaggle/kaggle.json`):
     ```bash
     kaggle competitions download -c instacart-market-basket-analysis -p data/raw
     ```
3. Unzip everything so that these six files are directly in `data/raw/`:

```
data/raw/orders.csv
data/raw/order_products__prior.csv
data/raw/order_products__train.csv
data/raw/products.csv
data/raw/aisles.csv
data/raw/departments.csv
```

`data/raw/` and `data/warehouse/` are gitignored. Do not commit CSVs or the `.duckdb` file.

## 3. Run the pipeline

Run all commands from the project root. Each script can be run independently.

| Step | Command | Phase |
|---|---|---|
| Extract | `python etl/extract.py` | 2 |
| Transform | `python etl/transform.py` | 2 |
| Load into DuckDB | `python etl/load.py` | 2 |
| Validate warehouse | `python etl/validate.py` | 2 |
| Tests | `pytest` | 2 |
| Association rules | `python mining/association_rules.py` | 4 |
| Apriori vs FP-Growth benchmark | `python mining/benchmark.py` | 4 |
| Customer segmentation | `python mining/segmentation.py` | 4 |
| Reorder model (stretch) | `python mining/reorder_model.py` | 4 |
| Dashboard | `streamlit run dashboard/app.py` | 5 |
| Assemble the report | `python reports/build_report.py` | 6 |
| Submission report as PDF and Word | `python reports/build_pdf.py` (needs pandoc and Chrome or Edge) | 6 |

The OLAP demo queries are in `sql/olap_queries.sql`. The mining result files the dashboard reads are in `reports/results/` (committed), the assembled report is `reports/StoreSense_report.md`, and the demo script is [docs/DEMO_FLOW.md](docs/DEMO_FLOW.md). To host the dashboard for free on Streamlit Community Cloud, see [docs/DEPLOY.md](docs/DEPLOY.md).

## 4. Repository layout

```
data/raw/            Kaggle CSVs (gitignored)
data/warehouse/      storesense.duckdb (gitignored)
common/              shared paths and DuckDB connection helper (used by every module)
etl/                 extract, transform, load, validate
sql/                 schema.sql, olap_queries.sql
mining/              association rules, benchmark, segmentation, reorder model
dashboard/           Streamlit app and pages
notebooks/           EDA notebook
reports/figures/     saved charts for the report
tests/               ETL row-count and key-integrity tests
docs/                project brief
```

## 5. Dataset limitations

- **No prices.** Basket size (items per order) is used in place of the "monetary" part of RFM.
- **No calendar dates.** There is only day-of-week, hour, and days since the previous order, and that last value is capped at 30.
- **Day-of-week coding is undocumented.** We assume `order_dow = 0` means Sunday.


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)

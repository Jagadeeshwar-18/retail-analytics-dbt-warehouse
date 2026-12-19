# Retail Analytics dbt Warehouse

Modular **Analytics Engineering** project built with **dbt** to transform raw retail e-commerce data into tested, BI-ready dimensional and fact models.

## Data Lineage

```mermaid
flowchart LR
    A[Raw CSV Seeds] --> B[Staging Layer<br/>Clean & Standardize]
    B --> C[Core Marts<br/>customers & orders]
    C --> D[Data Quality Tests]
    D --> E[BI & Analytics]
```

- **Seeds:** Raw customer, order, and payment source tables.
- **Staging:** Source-conformed SQL models handling renaming, type casting, and amount normalization.
- **Marts:** Business-ready fact and dimension models (`customers`, `orders`) built for KPI and cohort analysis.
- **Testing:** Automated uniqueness, not-null, accepted-values, and relationship tests.

## Quick Start (Windows PowerShell)

```powershell
Copy-Item .env.example .env
pip install dbt-duckdb sqlfluff
dbt seed
dbt run
dbt test
```

## CI & Quality

- Automated SQL linting runs on every push via GitHub Actions (`.github/workflows/dbt-ci.yml`).
- Follow conventions in `CONTRIBUTING.md` before adding new staging or mart models.

## License

Licensed under the [MIT License](LICENSE).

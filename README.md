# dbt_new

A dbt project for transforming source data in Databricks using a bronze, silver, and gold data model.

## Overview

The project is organized around the medallion architecture:

- **Bronze**: Views over source sales, returns, customer, date, product, and store tables.
- **Silver**: Business-ready sales information joined across product and customer dimensions.
- **Gold**: Deduplicated items data for snapshot-based history tracking.
- **Tests**: Built-in and custom tests for uniqueness, completeness, accepted values, and non-negative amounts.

## Data flow

```text
Databricks source tables
        |
        v
Bronze models (view or table)
        |
        v
Silver sales model
        |
        v
Gold items snapshot
```

The source tables are defined in `models/source/sources.yml`:

- `fact_sales`
- `fact_returns`
- `dim_customer`
- `dim_date`
- `dim_product`
- `dim_store`
- `items`

## Prerequisites

- Python 3.10 or later
- Databricks SQL warehouse access
- Databricks catalog, schema, and personal access token
- dbt with the Databricks adapter

Install dbt and the Databricks adapter:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install dbt-databricks
```

## Databricks configuration

Create a local `profiles.yml` outside version control, or use this project location:

```yaml
dbt_new:
  target: dev
  outputs:
    dev:
      type: databricks
      catalog: "<development-catalog>"
      schema: default
      host: "<workspace-host>"
      http_path: "<sql-warehouse-http-path>"
      token: "{{ env_var('DATABRICKS_TOKEN') }}"
      threads: 4
    prod:
      type: databricks
      catalog: "<production-catalog>"
      schema: default
      host: "<workspace-host>"
      http_path: "<sql-warehouse-http-path>"
      token: "{{ env_var('DATABRICKS_TOKEN') }}"
      threads: 4
```

Set the token in PowerShell before running dbt:

```powershell
$env:DATABRICKS_TOKEN = "<your-databricks-token>"
```

Never commit `profiles.yml`, `profilePS.yml`, `.env` files, or Databricks access tokens. The project `.gitignore` excludes these files.

By default, dbt uses the `dev` target. Select `prod` when needed:

```powershell
dbt run --target prod
```

## Run the project

From the `dbt_new` directory:

```powershell
dbt debug
dbt deps
dbt seed
dbt run
dbt test
dbt snapshot
```

Useful commands:

```powershell
# Build models and run tests
dbt build

# Run one model and its downstream models
dbt run --select bronze_sales+

# Run tests for a model
dbt test --select bronze_sales

# Run one snapshot
dbt snapshot --select gold_items

# Generate documentation
dbt docs generate
dbt docs serve
```

## Project structure

```text
dbt_new/
|-- analyses/       Jinja and SQL analysis examples
|-- macros/         Reusable Jinja macros and schema naming logic
|-- models/
|   |-- source/     Source table definitions
|   |-- bronze/     Raw source views
|   |-- silver/     Joined and aggregated sales models
|   `-- gold/       Final reporting and snapshot inputs
|-- seeds/          Small reference data loaded with dbt
|-- snapshots/      Slowly changing dimension configuration
|-- tests/          Generic and singular data tests
|-- dbt_project.yml Project and materialization configuration
`-- profiles.yml    Local Databricks connection configuration
```

## Materialization and schema behavior

The project materializes:

- Bronze models as tables by default, except `bronze_sales` and `bronze_date`, which are configured as views.
- Silver and gold models as tables.
- The project customizes schema names with `macros/generate_schema.sql`.

Bronze, silver, and gold models are assigned to matching schemas in `dbt_project.yml`.

## Testing

Tests include:

- Unique and non-null checks on sales and store keys
- A warning for unexpected store countries
- A custom `generic_non_negative` test for gross sales amounts
- A singular test that identifies negative sales amounts

Run the complete test suite with:

```powershell
dbt test
```

## Resources

- [dbt documentation](https://docs.getdbt.com/)
- [Databricks dbt adapter](https://docs.getdbt.com/docs/core/connect-data-platform/databricks/setup)

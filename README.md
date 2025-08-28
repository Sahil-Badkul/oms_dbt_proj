# 🚀 My First dbt Project with Snowflake

This document provides an overview of my **first dbt project**, where I connected **dbt (data build tool)** with **Snowflake** as the data warehouse.  
dbt was utilized fully for **data transformation**, enabling me to build **scalable, tested, and documented pipelines**.

---

## 📑 Table of Contents
1. [DBT Model and Scalable Pipelines](#dbt-model-and-scalable-pipelines)  
2. [DBT Sources, Seeds, and Analysis](#dbt-sources-seeds-and-analysis)  
3. [DBT Tests](#dbt-tests)  
4. [DBT Docs Blocks](#dbt-docs-blocks)  
5. [Jinja](#jinja)  
6. [DBT Macros](#dbt-macros)  
7. [DBT Packages](#dbt-packages)  
8. [DBT Materializations](#dbt-materializations)  
9. [Commands Used](#commands-used)  
10. [Architecture](#architecture)  

---

## 1. DBT Model and Scalable Pipelines
- **Models** in dbt are simply SQL files that define transformations.  
- I organized models into **staging, intermediate, and mart layers** to ensure scalability.  
- Using `ref()` ensures dependency management between models.  

---

## 2. DBT Sources, Seeds, and Analysis
- **Sources**: Defined raw tables from Snowflake in `schema.yml`.  
- **Seeds**: Loaded small static CSV files into Snowflake using `dbt seed`.  
- **Analysis**: Created lightweight analysis files to support ad-hoc reporting.  

---

## 3. DBT Tests
- Used **built-in tests** (`not_null`, `unique`, `accepted_values`).  
- Created **custom generic tests** (e.g., `string_not_empty`).  
- Ensured data quality and reliability across models.  

---

## 4. DBT Docs Blocks
- Added documentation for models and columns in `schema.yml`.  
- Used `dbt docs generate` and `dbt docs serve` to build an interactive **data catalog**.  

---

## 5. Jinja
- Leveraged **Jinja templating** for dynamic SQL.  
- Example: Loops, `if` conditions, and variables.  

---

## 6. DBT Macros
- Learned to create **reusable Jinja functions** with macros.  
- Example: A macro to trim whitespace or generate dynamic schema names.  

---

## 7. DBT Packages
- Installed **community packages** (via `dbt deps`) for extended functionality.  
- Example: `dbt_utils` for generic macros/tests.  

---

## 8. DBT Materializations
- Learned different materializations:
  - **View** → lightweight layer.  
  - **Table** → persisted data.  
  - **Incremental** → update only new/changed data.  
  - **Ephemeral** → inlined SQL (no physical table).  

---

## 9. Commands Used
```bash
# Install dbt
python -m pip install dbt-core dbt-snowflake

# Initialize dbt project
dbt init

# Run models
dbt run

# Run tests
dbt test

# Check source freshness
dbt source freshness

# Generate and serve docs
dbt docs generate
dbt docs serve

# Install dependencies (packages)
dbt deps

# Take snapshots
dbt snapshot
````

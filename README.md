# Data Quality Framework in Snowflake with Cortex Code (CoCo): DMFs, error logging, anomalies and a Streamlit dashboard

**Build an enterprise-style data quality framework on a banking dataset in Snowflake: profiling, system and custom Data Metric Functions (DMFs), a rule config table, failed-record logging, anomaly detection, a scheduled run, and a Streamlit monitoring dashboard. Cortex Code (CoCo) generated the SQL from one step-by-step instruction file, and every generated script is here.**

![Project overview](docs/project_main_image.png)

▶️ **Video walkthrough:** [Data Quality Framework in Snowflake](https://youtu.be/lh7IJwNew1M) · ✍️ **Article:** [13 Practical Steps to Build a Data Quality Framework in Snowflake](https://medium.com/@deepti.agl2912/13-practical-steps-to-build-a-data-quality-framework-in-snowflake-%EF%B8%8F-e6edbc272142)

---

## What this project does

The source is a synthetic banking dataset in `BANKING_DQ_DB.RAW` (`BRANCHES`, `CUSTOMERS`, `ACCOUNTS`, `TRANSACTIONS`, `LOAN_APPLICATIONS`) with deliberate problems mixed in.

[`01_DQ_instructions/data_quality_framework.md`](01_DQ_instructions/data_quality_framework.md) is the prompt file given to CoCo. It walks through 8 steps and asks CoCo to confirm each one before moving on. The output is in `Generated_files/`:

| File | What's in it |
|---|---|
| `DQ_data_profiling.sql` | Profiling queries: keys, nulls, distinct values, ranges, date and status columns per table. |
| `DQ_Proposed_Rules.sql` | Recommended rules per table and column. |
| `DQ_Rules.sql` | 8 custom DMFs (email, phone and IFSC format, positive amount, non-negative balance, credit score range, future dates, approved ≤ requested loan) plus system DMFs, attached to the tables with `DATA_METRIC_SCHEDULE = 'TRIGGER_ON_CHANGES'`. |
| `DQ_Framework_Config.sql` | Schema `DQ_MONITORING` with `DQ_RULE_CONFIG`, `DQ_RUN_CONTROL`, `DQ_RULE_RESULTS`, `DQ_ERROR_RECORDS`, `DQ_ANOMALY_RESULTS`. |
| `DQ_Orchestration.sql` | `SP_RUN_DQ_FRAMEWORK(run_type)`: runs every active rule, logs results and failed rows, flags anomalies, and scores data quality. A daily task example is included. |
| `DQ_cleanup.sql` | Drops everything the framework created. |

`DQ_MONITORING_DASHBOARD/` is a Streamlit in Snowflake app with Overview, Results, Anomalies and Coverage tabs.

## Architecture

```mermaid
flowchart LR
    RAW[("BANKING_DQ_DB.RAW<br/>5 banking tables")] --> DMF["System + custom DMFs<br/>TRIGGER_ON_CHANGES"]
    CFG[("DQ_RULE_CONFIG")] --> SP["SP_RUN_DQ_FRAMEWORK"]
    RAW --> SP
    TASK["Task (daily, optional)"] -.-> SP
    SP --> RC[("DQ_RUN_CONTROL")]
    SP --> RR[("DQ_RULE_RESULTS")]
    SP --> ER[("DQ_ERROR_RECORDS")]
    SP --> AN[("DQ_ANOMALY_RESULTS")]
    RR & ER & AN & DMF --> UI["Streamlit DQ dashboard"]
    CoCo{{"CoCo + instruction file"}} -.generates.-> DMF & CFG & SP & UI
```

## Prerequisites

- A Snowflake **Enterprise** edition account (Data Metric Functions need Enterprise; trial accounts can be Enterprise).
- `ACCOUNTADMIN`, or a role with `EXECUTE DATA METRIC FUNCTION` and the `SNOWFLAKE.DATA_METRIC_USER` database role.
- A running warehouse. The setup script doesn't create one, so `USE WAREHOUSE <your_warehouse>;` first.
- Optional: Cortex Code (CoCo) to regenerate the framework from the instruction file.

## Setup and run order

```bash
git clone https://github.com/deept-agl/Data_quality_framework_with_Snowflake_CoCo.git
```

| # | File | What happens |
|---|---|---|
| 1 | `00_setup/00_load_synthetic_data.sql` | Creates `BANKING_DQ_DB.RAW` and loads the 5 tables, with a second batch that adds bad records. |
| 2 | `Generated_files/DQ_data_profiling.sql` | Run the profiling queries and read the results. |
| 3 | `Generated_files/DQ_Proposed_Rules.sql` | Review the proposed rules. |
| 4 | `Generated_files/DQ_Rules.sql` | Creates and attaches the DMFs. |
| 5 | `Generated_files/DQ_Framework_Config.sql` | Creates `DQ_MONITORING` and loads the rule config. |
| 6 | `Generated_files/DQ_Orchestration.sql` | Creates the procedure. Run `CALL BANKING_DQ_DB.DQ_MONITORING.SP_RUN_DQ_FRAMEWORK('MANUAL');` and, if you like, uncomment the daily task. |
| 7 | `DQ_MONITORING_DASHBOARD/` | Create a Streamlit app from `DQ_MONITORING_DASHBOARD.py` (or `snow streamlit deploy` from that folder). |

**Want CoCo to build it?** Run step 1, then give CoCo `01_DQ_instructions/data_quality_framework.md` and let it go step by step. Compare with `Generated_files/`.

No secrets or config files.

## Expected output

- `DQ_RULE_RESULTS` has one row per rule per run with pass/fail counts. `DQ_ERROR_RECORDS` holds the failing rows, like bad emails, invalid IFSC codes, negative balances, credit scores out of range, future dates and loans approved above the requested amount.
- `DQ_ANOMALY_RESULTS` flags unusual jumps compared with earlier runs.
- The dashboard shows an overall DQ score, results by table and rule, anomalies, and which tables and columns are covered.
- DMF results also appear in Snowsight on each table's Data Quality tab.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Unsupported feature 'DATA METRIC FUNCTION'` | You need Enterprise edition. |
| DMF results are empty | `TRIGGER_ON_CHANGES` runs after DML. Insert or update a row, wait a few minutes, then check `SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_RESULTS`. |
| `No active warehouse` | `USE WAREHOUSE <your_warehouse>;` before running the scripts. |
| Dashboard shows no data | Run `SP_RUN_DQ_FRAMEWORK('MANUAL')` at least once. |

## Cleanup

Run `Generated_files/DQ_cleanup.sql`, drop the Streamlit app and any task you created, then `DROP DATABASE IF EXISTS BANKING_DQ_DB;`.

## What you'll learn

- System and custom Data Metric Functions, and attaching them to tables
- A config-driven DQ framework with run control, results and error logging
- Simple anomaly detection on DQ metrics
- Using Cortex Code with a structured instruction file to generate a whole framework
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.

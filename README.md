# Daily KPI Monitor (n8n)

An n8n workflow that checks daily transaction and active-user KPIs, validates the data, and raises an alert when either metric drops 10% or more versus the previous day.

> **Data note:** All data is **synthetic**, generated inside the workflow. No external apps or real user data are used. The goal is to demonstrate workflow design, data validation, and conditional logic.

## Business problem

Product and growth teams need to notice sudden drops in transactions or active users quickly, and know whether the data behind the alert can be trusted before acting on it.

## Workflow design

The workflow has four stages:

| Stage | Nodes | Purpose |
|---|---|---|
| 1. Simulate data | Manual Trigger, Generate Simulated Data | Produce 14 days of synthetic records (date, transactions, successful transactions, active users). The last day contains a deliberate drop to test the alert path. |
| 2. Calculate KPIs | Calculate KPIs | Compute success rate, day-over-day % change for transactions and active users, and an `alert` flag when either change is -10% or lower. |
| 3. Validate data | Validate Data, Get Latest Day | Check data quality before any alert is produced (see below). Then select the latest day. |
| 4. Anomaly check and output | Anomaly Detected?, Build Alert Output, Build Stable Output | Branch on the alert flag. Produce an ALERT (with severity) or a STABLE status. |

### Validation rules

The workflow stops with an error listing every problem if any of these fail:

- Dates have the `YYYY-MM-DD` format, are unique, and are in ascending order.
- At least 2 days of data are present.
- Counts are non-negative integers.
- Successful transactions do not exceed total transactions.
- Active users are not zero on a day with transactions.
- Success rate is within 0–100%.

### Alert severity

- **HIGH**: transactions or active users drop by 25% or more.
- **MEDIUM**: drop of 10% to under 25%.

## Output

Each run ends with one object containing `status`, `severity`, `date`, `title`, the key metrics, a `suggested_action`, and `days_validated`.

Sample run result (synthetic data):

- Status: **ALERT**, severity **HIGH**
- Date: 2026-12-10
- Transactions: 776 (-25.67% vs previous day)
- Active users: 340 (-27.66% vs previous day)
- Success rate: 94.85%
- Days validated: 14

See `screenshots/01_build_alert_output.png`.

## Workflow canvas

![Workflow canvas](screenshots/02_workflow_canvas.png)

## Validation output

All 14 days pass the validation checks. The Validate Data node outputs the same records, and the calculated KPIs are visible for each day. The final day is flagged with `alert: true`.

![Validate Data output](screenshots/03_validate_data_passed.png)

## How to run

1. Open n8n (Cloud, or locally with `docker run -it --rm -p 5678:5678 n8nio/n8n`).
2. Go to **Workflows → Import from file** and select `workflow/daily_kpi_monitor.json`.
3. Click **Execute workflow**.
4. Open the **Build Alert Output** node to see the result, or **Build Stable Output** if no alert is raised.

To test the validation step, edit a value in **Generate Simulated Data** so that `successful` is greater than `transactions`, run again, and confirm the workflow stops at **Validate Data** with an error message.

## Tools

- n8n (workflow automation, JavaScript Code nodes, IF node)
- JavaScript (data generation, KPI calculation, validation)

## Possible next steps

- Replace the Build Alert Output node with an LLM node to write a short explanation, keeping the validation step to check that any numbers in the text match the source data.
- Connect a real data source (PostgreSQL) and a notification channel (Telegram or email).

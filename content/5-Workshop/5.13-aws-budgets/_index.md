---
title: "Cost Control with AWS Budgets ($200)"
date: 2026-11-29
weight: 13
chapter: false
pre: " <b> 5.13. </b> "
aliases:
  - /5-workshop/5.8-aws-budgets/
  - /vi/5-workshop/5.8-aws-budgets/
---

In this section, we configure an **AWS Budgets** cost budget (`exammaker-200usd-budget`) with a fixed **$200.00/Quarterly** ceiling aggregated by `Unblended costs` and **4 automated email alert thresholds** to keep total project spending strictly under control.

---

## 1. Create $200.00 Quarterly Cost Budget

### Step 1: Choose Advanced Cost Budget Setup

1. Open **AWS Billing and Cost Management → Budgets → Create budget**.
2. Select `Customize (advanced)` → `Cost budget - Recommended`.

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/16.png" alt="Select Customize advanced and Cost budget">

### Step 2: Set Budget Name & $200.00 Quarterly Amount

- **Budget name:** `exammaker-200usd-budget`
- **Period:** `Quarterly`
- **Budget renewal type:** `Recurring budget`
- **Budgeting method:** `Fixed`
- **Budgeted amount:** `$200.00`

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/16.2.png" alt="Configure exammaker-200usd-budget with $200 quarterly ceiling">

### Step 3: Scope All AWS Services & Aggregate by `Unblended costs`

- **Budget scope:** `All AWS services (Recommended)`
- **Aggregate costs by:** `Unblended costs` — measures gross consumption before AWS Credits are applied, giving accurate visibility into the real burn rate.

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/16.3.png" alt="Select All AWS services scope and Unblended costs aggregation">

## 2. Configure 4 Budget Alert Thresholds

### Configure & Verify 4 Email Alert Thresholds

Attach **4 automated email alerts** so the team receives early warnings before reaching the quarterly ceiling:

1. **Actual cost > `50%`** (`$100.00`) — `Not exceeded`
2. **Actual cost > `80%`** (`$160.00`) — `Not exceeded`
3. **Actual cost > `100%`** (`$200.00`) — `Not exceeded`
4. **Forecasted cost > `80%`** (`$160.00`) — `Not exceeded`

<img src="/fcj-workshop-template/images/5-Workshop/5.8-aws-budgets/17.png" alt="Verify 4 budget alert thresholds in Not exceeded state">

## 3. Verification via AWS CLI

```bash
# Run the automated verification script for the quarterly AWS Budget
./infra/budgets/verify-budgets.sh

# Or inspect the budget directly via AWS CLI
aws budgets describe-budget \
  --account-id <YOUR_AWS_ACCOUNT_ID> \
  --budget-name exammaker-200usd-budget
```

> **Tip — FinOps Note: Why Unblended Costs Matter**
>
> - On accounts funded by AWS Credits, tracking net post-credit costs can report `$0` until credits are completely exhausted.
> - Aggregating by **Unblended costs** tracks the real gross burn rate immediately, firing early email warnings at **50% actual** and **80% forecasted** spend.

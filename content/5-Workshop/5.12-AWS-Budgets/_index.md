---
title : "Cost Control with AWS Budgets ($200/Quarter)"
weight : 12
chapter : false
pre : " <b> 5.12. </b> "
aliases:
  - "/en/5-workshop/5.12-section/"
  - "/en/5-workshop/5.13-aws-budgets/"
---

In this final AWS configuration section (`5.12`), we establish an **AWS Budgets** financial guardrail (`exammaker-200usd-budget`) with a fixed **\$200.00/Quarterly** ceiling aggregated by `Unblended costs` and **4 automated email alert thresholds** governing all resources provisioned across Sections `5.3` through `5.11`.

---

### 1. Create \$200.00 Quarterly Cost Budget

#### Step 1: Choose Advanced Cost Budget Setup

1. Open **AWS Billing and Cost Management → Budgets → Create budget**.
2. Select `Customize (advanced)` → `Cost budget - Recommended`.

![Select Customize advanced and Cost budget]({{< relurl "images/workshop-evidence/5.12-aws-budgets/01-select-customize-advanced-and-cost-budget.png" >}})

#### Step 2: Set Budget Name & \$200.00 Quarterly Amount

* *Budget name:* `exammaker-200usd-budget`
* *Period:* `Quarterly` (Chosen because AWS Budgets supports standard `Daily`/`Monthly`/`Quarterly`/`Annually` cycles without a custom 2-month period; a single `Quarterly` budget covers the project's entire 2-month development and demo window under one \$200.00 ceiling)
* *Budget renewal type:* `Recurring budget`
* *Budgeting method:* `Fixed`
* *Budgeted amount:* `\$200.00`

![Configure exammaker-200usd-budget with $200.00 quarterly ceiling]({{< relurl "images/workshop-evidence/5.12-aws-budgets/02-configure-exammaker-200usd-budget-with-200-00-quarterly-ceiling.png" >}})

#### Step 3: Scope All AWS Services & Aggregate by `Unblended costs`

* *Budget scope:* `All AWS services (Recommended)`
* *Aggregate costs by:* `Unblended costs` (measures gross consumption before AWS Credits are applied, giving accurate visibility into real burn rate).

![Select All AWS services scope and Unblended costs aggregation]({{< relurl "images/workshop-evidence/5.12-aws-budgets/03-select-all-aws-services-scope-and-unblended-costs-aggregation.png" >}})

---

### 2. Configure 4 Budget Alert Thresholds

#### Configure & Verify 4 Email Alert Thresholds

Attach **4 automated email alerts** so the team receives early warnings before reaching the quarterly ceiling:

1. **Actual cost > `50%`** (`\$100.00`) — `Not exceeded`
2. **Actual cost > `80%`** (`\$160.00`) — `Not exceeded`
3. **Actual cost > `100%`** (`\$200.00`) — `Not exceeded`
4. **Forecasted cost > `80%`** (`\$160.00`) — `Not exceeded`

![Verify 4 budget alert thresholds in Not exceeded state]({{< relurl "images/workshop-evidence/5.12-aws-budgets/04-verify-4-budget-alert-thresholds-in-not-exceeded-state.png" >}})

---

### 3. Verification via AWS CLI

```bash
# Run the automated verification script for the $200/Quarter AWS Budget
./infra/budgets/verify-budgets.sh

# Or inspect the budget directly via AWS CLI
aws budgets describe-budget \
  --account-id <AWS_ACCOUNT_ID> \
  --budget-name exammaker-200usd-budget \
  --query 'Budget.{Name:BudgetName,TimeUnit:TimeUnit,Amount:BudgetLimit.Amount,Unit:BudgetLimit.Unit,IncludeCredit:CostTypes.IncludeCredit}'
```

{{% notice tip %}}
**FinOps Note — Why `Unblended costs` Matters:**
- On accounts funded by AWS Credits, tracking net post-credit costs reports `\$0` until credits are completely exhausted.
- Aggregating by **`Unblended costs`** tracks consumption before excluded credits, subject to billing delay, firing early email warnings at **50% (\$100.00)** actual and **80% (\$160.00)** forecasted spend.
{{% /notice %}}

**Budget scope:** the USD 200 development/demo credit does not renew when the recurring budget starts a new quarter. Check that the budget period covers the project window; two months can span two calendar quarters. Set `CostTypes.IncludeCredit=false` and `IncludeRefund=false` as in `infra/budgets/setup-budgets.sh`, rather than relying only on the `Unblended costs` label. Billing and forecasts have delay. The budget sends alerts, not an automatic service shutdown; API/worker quotas and token ceilings remain necessary.

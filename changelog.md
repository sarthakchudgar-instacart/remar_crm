# Changelog — Retailer Marketing Holdout

A log of all changes made to the Mode dashboard and related SQL queries each holdout cycle.
Entries are in reverse chronological order (newest first).

---

## Format

```
### YYYY-MM-DD — [Half] — [Brief description]
- **Who:** [Name or "Claude (automated)"]
- **Dashboard:** [Mode dashboard name + URL]
- **Queries changed:** [List of query names]
- **What changed:** [Specific changes]
- **Verified:** [Yes/No + notes]
```

---

## Log

---

### 2026-03-24 — H1 2026 — Swapped experiment name across all 8 Comar queries

- **Who:** Claude (assisted by Sarthak Chudgar)
- **Dashboard:** [CRM Strategy & Opportunity Dashboard](https://app.mode.com/instacart/reports/89dacb38f234)
- **Queries changed:** 07a, 07b, 07c, 07d, 07e, 07f, 07g, 07h
- **What changed:**
  - In all 8 queries: replaced `experiment_name = 'crm_h1_2025_retailerholdout'` → `experiment_name = 'crm_h1_2026_retailerholdout'`
  - Each query had 2 occurrences (one in `base` CTE, one in `impact_data` CTE) — 16 total substitutions
  - Python Notebook: reviewed, no changes needed (visualization only)
  - No date filters exist in any of these queries — none were added or modified
- **Verified:** Pending user confirmation that queries run successfully in Mode

#### What these queries do (plain English)

All 8 queries follow the same pattern: they pull from Instacart's Expy experiment results table (`instadata.experiments.experiment_results`) and compare users who received retailer marketing (`campaign_send` variant) against users who were held out (`control`). The goal is to measure the **incremental lift** of sending retailer marketing CRM.

Each query has two CTEs:
- **`base`** — pulls daily `percent_change` and `p_value`, labels statistical significance, and nulls out the percent change if results aren't sig (to avoid misleading reads)
- **`impact_data`** — pulls cumulative impact for both arms and pivots them side by side

The final `SELECT` computes: `(variant impact − control impact) × % of users in variant` to scale per-user lift to the full population.

The 8 queries each track a different metric:

| Query | Metric | Question it answers |
|---|---|---|
| 07a: Comar crm iGTV | `cov_gtv_per_user` | Did retailer CRM drive more gross transaction value? |
| 07b: Comar crm imao | `incentives_incremental_mao_365d_deduped` | Did it drive more orders from incentivized users (365-day window)? |
| 07c: Comar crm Retailer iGMV | `retail_incentives_incremental_actuals_gmv_deduped` | Did it drive more retailer-specific gross merchandise value? |
| 07d: Comar crm Spend | `actual_incentives_spend_per_user` | How much did we spend on coupons, and what was the incremental portion? |
| 07e: Comar iactivations | `user_overall_activations_deduped` | Did it bring in new users placing their first order? |
| 07f: Comar iresurrections | `resurrectors_per_user_unbounded` | Did it win back lapsed users? |
| 07g: Comar crm Ads Revenue | `cov_ads_net_revenue_per_user` | Did it also lift ads net revenue? |
| 07h: Comar crm imao | `mao_overall` | Broadest view — did it lift overall monthly active orders? |

Together they answer: *was retailer marketing worth it?* — across spending, orders, user acquisition, retention, and ad revenue.

---

*Last updated: 2026-03-24*

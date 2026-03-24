# Claude Context: Retailer Marketing Holdout — Mode Dashboard Updates

## Task Description

Every 6 months (H1: ~Jan 1 – Jun 30, H2: ~Jul 1 – Dec 31), the Retailer Marketing Holdout resets with a new experiment. The Mode dashboard SQL must be updated to point to the new experiment name so that metrics reflect the current half's holdout data accurately.

The only change required each cycle is swapping the `experiment_name` value in each SQL query. No date filters exist in these queries — Expy handles date scoping internally via the experiment definition.

This is a recurring, semi-annual task. This file serves as a repeatable runbook so Claude can execute it autonomously each cycle.

---

## Background

Instacart's CRM team runs a Retailer Marketing Holdout (80/20 split) using a webhook + targeting approach (via Roulette/Expy). The holdout prevents ~20% of users from receiving retailer marketing messages, allowing measurement of incremental lift. A Mode dashboard tracks holdout performance using SQL queries that must be refreshed each period.

**Reference doc:** https://docs.google.com/document/d/1zK7YYFD6fC9pvP-xpoOYreccYjm5xvN7A3Ld6ZUH6pc/edit
**Mode dashboard:** https://app.mode.com/instacart/reports/89dacb38f234 (CRM Strategy & Opportunity Dashboard)
**Expy pattern:** https://roulette.instacart.tools/expy/production/{experiment_name}?viewDim=all%3A+all&aggType=cumulative&sortOrder=key_metrics&impactType=weekly&cohortType=cumulative

---

## How to Get Context / When Stuck

- **Glean** has a lot of internal context — use it freely to look up experiment names, past holdouts, DRIs, naming conventions, etc.
- **Other MCP connectors** (Slack, Jira, Confluence, Roulette) may also have relevant context
- **Ask the user** if anything is unclear — especially for the new experiment name or launch date

---

## Inputs Required from User Each Run

| Input | Description | Example |
|---|---|---|
| `experiment_name` | The new Roulette/Expy experiment name for this half | `crm_h1_2026_retailerholdout` |
| `prior_experiment_name` | The previous half's experiment name (to find/replace) | `crm_h1_2025_retailerholdout` |
| `mode_dashboard_url` | Confirm if the dashboard URL has changed | `https://app.mode.com/instacart/reports/89dacb38f234` |

> **Note:** No date inputs are needed — these queries have no hardcoded date filters. Expy scopes data to the experiment window automatically.

---

## Step-by-Step Instructions

### Step 1 — Gather Inputs
Ask the user for the new `experiment_name` and the `prior_experiment_name` to replace. Confirm the Mode dashboard URL is unchanged before proceeding.

### Step 2 — Check for Browser Access
Try using Claude in Chrome to open the Mode dashboard. If browser access is unavailable, proceed manually: ask the user to paste SQL queries one at a time (07a through 07h), then provide exact find/replace instructions for each.

### Step 3 — Check the Python Notebook First
The dashboard has one Python Notebook — paste or review it first. In the current version it is purely a visualization layer (funnel charts for Email/Push/SMS channels) with no experiment references. Confirm this is still true; if so, skip it.

### Step 4 — Update Queries 07a–07h
For each of the 8 queries, the only change is:

**Find:** `[prior_experiment_name]`
**Replace with:** `[experiment_name]`

Each query references the experiment name exactly **2 times** — once in the `base` CTE and once in the `impact_data` CTE. There are no other half-specific references to update.

### Step 5 — Verify
After each save, confirm the query runs without errors. Check that results are non-empty (data should appear from the experiment's launch date onward).

### Step 6 — Update Logs
After the user confirms all queries are saved and running, update this file's **Known Details by Half** table and **Task History** section, and add an entry to `changelog.md`.

---

## Dashboard Structure

**Dashboard:** CRM Strategy & Opportunity Dashboard
**URL:** https://app.mode.com/instacart/reports/89dacb38f234
**Total queries:** 1 Python Notebook + 24 SQL queries
**Queries updated each cycle:** 07a–07h (8 queries)

### Query Inventory — 07a to 07h

All 8 queries share the same structure: a `base` CTE + `impact_data` CTE, both filtering on `instadata.experiments.experiment_results`. They differ only in the `metric_name` they track.

| Query | Metric Name | What It Measures |
|---|---|---|
| **07a** Comar crm iGTV | `cov_gtv_per_user` | Covariance-adjusted Gross Transaction Value per user — did retailer CRM drive more spending? |
| **07b** Comar crm imao | `incentives_incremental_mao_365d_deduped` | Incremental Monthly Active Orders (365-day, deduped) — did it drive more orders from incentivized users? |
| **07c** Comar crm Retailer iGMV | `retail_incentives_incremental_actuals_gmv_deduped` | Retailer Gross Merchandise Value — did it drive more retailer-specific GMV? |
| **07d** Comar crm Spend | `actual_incentives_spend_per_user` | Coupon/incentives spend per user — how much did we spend, and what was the incremental portion? |
| **07e** Comar iactivations | `user_overall_activations_deduped` | Activations — did retailer CRM bring in new users who placed their first order? |
| **07f** Comar iresurrections | `resurrectors_per_user_unbounded` | Resurrections — did it win back lapsed users? |
| **07g** Comar crm Ads Revenue | `cov_ads_net_revenue_per_user` | Covariance-adjusted Ads net revenue per user — did it also lift ad revenue? |
| **07h** Comar crm imao | `mao_overall` | Overall Monthly Active Orders — broadest view of order activity lift |

### How Each Query Works (Plain English)

Every query compares two groups: users who received retailer marketing (`campaign_send`) vs. users held out (`control`). The logic:

1. **`base` CTE** — pulls daily `percent_change` and `p_value` from Expy, then labels statistical significance (stat sig / approaching / not sig). If not sig, the percent change is nulled to avoid misleading.
2. **`impact_data` CTE** — pulls cumulative impact values for both arms and pivots them side-by-side.
3. **Final SELECT** — joins both CTEs and computes incremental impact = `(variant impact − control impact) × % of users in variant arm`. This scales per-user lift to the full population.

Together the 8 queries measure whether retailer marketing drove incremental GTV, GMV, orders, activations, resurrections, ad revenue — and whether the coupon spend was worth it.

---

## Known Details by Half

| Half | Experiment Name | Launch Date | End Date | Split | DRI |
|---|---|---|---|---|---|
| H1 2026 | `crm_h1_2026_retailerholdout` | 2026-01-02 | 2026-06-30 | 80/20 | Heajin Joung |
| H1 2025 | `crm_h1_2025_retailerholdout` | *(confirm)* | 2025-06-30 | 80/20 | *(confirm)* |

> Update this table each cycle after confirming experiment names with the DRI or via Glean/Roulette.

---

## Roulette / Expy Info

- **H1 2026 Roulette URL:** https://roulette.instacart.tools/roulette/production/features/crm_h1_2026_retailerholdout
- **H1 2026 Expy URL:** https://roulette.instacart.tools/expy/production/crm_h1_2026_retailerholdout
- Control = holdout (no send) | Variant = campaign_send (send)
- Feature flag naming pattern: `crm_{h1|h2}_{year}_retailerholdout`

---

## Task History

| Run Date | Executor | Half | Experiment Name | Mode Dashboard | Queries Updated | Summary |
|---|---|---|---|---|---|---|
| 2026-03-24 | Claude (Sarthak) | H1 2026 | `crm_h1_2026_retailerholdout` | CRM Strategy & Opportunity Dashboard | 07a–07h (16 substitutions) | Swapped `crm_h1_2025_retailerholdout` → `crm_h1_2026_retailerholdout` in all 8 Comar queries. Python notebook required no changes. No date filters existed in any query. |

---

*Last updated: 2026-03-24*

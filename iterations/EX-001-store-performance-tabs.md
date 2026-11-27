# EX-001 — Align Store Performance tab filters and make them AI-explainable

> **Format example.** Objects are real GoodRetail names where known; every
> outcome, date and evidence value below is invented to show the shape.
> Delete this file once real entries exist.

| Field | Content |
|---|---|
| Date | — |
| Stage / scope | S3 · `ws:goodretail` (inherited by all children) |
| Problem / context | Tabs on *Store Performance* have different default date periods, and one widget ignores the region filter, so tabs disagree. The AI assistant answers "store revenue" with a different metric than the dashboard shows. |
| Investigation | Compared each tab's `filterContextRef`: tab 2 uses `mode: hidden` for region, others `active`. Widget `ignoreDashboardFilters` includes region on one table. No AI memory pins "store revenue". |
| Proposed solution | [proposed] One date default across tabs; region `readonly` everywhere; drop the stale ignore; drill from revenue KPI to *Product Category*; AUTO memory item pinning "store revenue" → `net_revenue`; regenerate the AI publisher report. Rejected: merging tabs (loses the per-tab layout users asked for). |
| Change sets | [EX-001.C1](#ex-001c1--dashboard-tab-filters-drills-and-ai-context), EX-001.C2 (pending: verify children) |
| State | deployed@goodretail |
| Expected effect | [expected] Same totals across tabs for the same period; AI answers "store revenue" with `net_revenue`. |
| Observed effect / evidence | [observed] Totals match across tabs (manual check). AI result: unknown — eval not run yet. |
| Learned | → [EX-F01](../findings.md#ex-f01) |
| Next step | Run eval cohort for revenue questions; check `physical-stores` inherits the tab change (C2). |

Links: — 

---

## EX-001.C1 — Dashboard tab filters, drills and AI context

Date: — · Profile: default · Toolchain: PySDK (NodeCLI: `divergent → EX-F01`, API: untested) · Artifact/commit: — · State: deployed@goodretail

| # | Stage | Scope | Object type | Object id(s) | Facet | Before → After | State | Inheritance | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | S3 | ws:goodretail | date-filter | store_performance tabs 1–3 | default period | 3M / 12M / YTD → 12M ×3 | deployed@goodretail | assumed | gd.py deploy log |
| 2 | S3 | ws:goodretail | dashboard-filter | region (tab 2 filter context) | `mode` | hidden → readonly | deployed@goodretail | assumed | gd.py deploy log |
| 3 | S3 | ws:goodretail | widget | store_ranking_table | `ignoreDashboardFilters` | [region] → [] | deployed@goodretail | assumed | gd.py deploy log |
| 4 | S3 | ws:goodretail | cross-filter | store_ranking_table | `ignoreCrossFiltering` | true → false | deployed@goodretail | assumed | gd.py deploy log |
| 5 | S3 | ws:goodretail | drill | revenue_kpi | `drillToDashboard` | — → product_category | deployed@goodretail | assumed | gd.py deploy log |
| 6 | S3 | ws:goodretail | widget | revenue_trend | `properties` (visual override) | default colors → brand palette | deployed@goodretail | assumed | gd.py deploy log |
| 7 | S3 | ws:goodretail | metric | net_revenue, gross_revenue | description | "" → disambiguating text | deployed@goodretail | assumed | gd.py deploy log |
| 8 | S3 | ws:goodretail | ai-memory | store_revenue_default | create (AUTO, keywords) | — → pins `net_revenue` | verified-live | n/a — ws-level, visible to children | GET memory item |
| 9 | S3 | ws:goodretail | report | store performance AI publisher report | regenerate | — | proposed | unknown | — |

Notes: rows 1–7 were one `gd.py deploy`; row 8 via API (not in clone — payload snapshot: —); row 9 pending because the publisher's API is not yet known.

# EX-C01 — Description and tag sweep on sales facts

> **Format example** of a standalone change set (no iteration yet). Values are
> invented. Delete once real entries exist.

Date: — · Stage: S3 · Profile: default · Toolchain: PySDK (others: untested) · Artifact/commit: — · State: local · Attached to iteration: —

| # | Stage | Scope | Object type | Object id(s) | Facet | Before → After | State | Inheritance | Evidence |
|---|---|---|---|---|---|---|---|---|---|
| 1 | S3 | ws:goodretail | fact | 15 `FCT_SALES.*_CHF` facts (list in commit) | description | mixed → "<meaning>; currency CHF; additive within fact grain" | local | — | — |
| 2 | S3 | ws:goodretail | fact | `FCT_SALES.*_LOCAL` | tags | — → `local-currency` | local | — | — |
| 3 | S3 | ws:goodretail | attribute | `FCT_SALES.IS_RETURN` | description | → "0/1 flag, SUM for count of returns" | local | — | — |

Why: the semantic pass in `field_categories.md` showed descriptions and tags were inconsistent across currency families.

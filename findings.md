# Findings

Reusable platform / toolchain behaviour. Newest last. Cite by ID from entries
instead of re-explaining.

| ID | Behaviour | Toolchain | Discovered in |
|---|---|---|---|
| [EX-F01](#ex-f01) | *Example:* filter-context edits land in different files per toolchain | PySDK vs NodeCLI | EX-001.C1 |

---

### EX-F01
**Filter-context edits land in different files per toolchain** *(format example)*

| | |
|---|---|
| Discovered in | EX-001.C1 |
| Date | — |
| Toolchain / API | PySDK `gd.py clone` vs NodeCLI `npm run clone` |
| Versions | unknown |
| Observed | PySDK writes a tab's filters to `analytics_model/filter_contexts/<id>.yaml`; NodeCLI inlines them as `filters:` in `dashboards/<id>.yaml` |
| Docs say | Documented in S3 README (structure notes) |
| Implication | A change set touching dashboard filters must name the file for the toolchain actually used; diffs from the other toolchain will look unrelated |

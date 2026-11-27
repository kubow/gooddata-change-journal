# GoodData change journal

Rules and vocabulary: [`../gooddata-change-journal.md`](../gooddata-change-journal.md) (skill).
Project vocabulary: [catalogue.md](catalogue.md) · Findings: [findings.md](findings.md)

## Context

| | |
|---|---|
| Topic | Semantic layer (current; add a row per topic as new ones start) |
| Project | `goodretail-handoff` — S3 `stage-3-analytics/`, S4 `stage-4-analytics-structure/` |
| Host | `goodretail.demo.cloud.gooddata.com` |
| Default profile / org | `goodretail` (`h8skdcgncj`) — *to confirm* |
| Parent workspace (S3 unit) | `goodretail` |
| Child workspaces (S4) | `distribution-centers`, `physical-stores`, `virtual` |
| Default toolchain | `PySDK` (`gd.py`) — *to confirm* |
| Other profiles in use | `navy`, `jan`, … (only named in entries when a change lands there) |

Entries name the profile/toolchain only when they deviate from these defaults.

## Legend

- **State:** `proposed` → `local` → `deployed@<profile>` → `verified-live` · `reverted` · `abandoned` · `blocked`
- **Labels:** [proposed]/[done] · [expected]/[observed] · [assumed]/[verified] · `unknown` = not supplied
- **IDs:** `SL-NNN` iteration · `SL-NNN.Cn` change set in an iteration · `SL-CNN` standalone change set · `F-NN` finding · `EX-…` format example (delete once real entries exist)

## Index

| ID | Date | Title | Stage | Areas | State | Links |
|---|---|---|---|---|---|---|
| [EX-001](iterations/EX-001-store-performance-tabs.md) | — | *Example:* align Store Performance tab filters and make them AI-explainable | S3 | dashboard, filters, drill, metric, ai-memory, report | deployed@goodretail | → EX-F01 |
| [EX-C01](changesets/EX-C01-description-sweep.md) | — | *Example:* description + tag sweep on sales facts | S3 | fact, metric | local | — |
| [EX-F01](findings.md#ex-f01) | — | *Example:* filter-context edits land in different files per toolchain | S3 | toolchain | — | from EX-001.C1 |

## Open next steps

| From | Next step | Blocked by |
|---|---|---|
| EX-001 | *Example:* check inheritance of the tab change into `physical-stores` | — |

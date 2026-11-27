# Catalogue — project vocabulary

The baseline object types and facets are in the skill
([`../gooddata-change-journal.md`](../gooddata-change-journal.md#object-catalogue-extensible)).
This file holds only what is **specific to this project**: resolved
ambiguities, added types, and where each type physically lives. Add to it when
an entry introduces something new.

## Resolved terms

| Term | Means here | Resolved | Source |
|---|---|---|---|
| `report` | GoodData AI publisher report | 2026-10-19 | user |
| "filter settings" | Dashboard-level: per-tab filter contexts, attribute/date filter config, cross-filter, drills, widget visual overrides — see *Dashboard composition* in the skill | 2026-10-19 | user |
| "AI knowledge" | **Ambiguous** — record per entry whether `ws-description` or `ai-knowledge-doc` | — | see-team-dev `docs/how-to/ai-knowledge-memory.md` |

## Where each type lives

| Object type | PySDK (`gooddata_layouts/<org>/workspaces/<ws>/`) | NodeCLI (`analytics/`) | API | In clone? |
|---|---|---|---|---|
| dataset / attribute / fact / label / relation / wdf-column | `ldm/datasets/*.yaml` | `datasets/*.yaml` | `/api/v1/layout/workspaces/{ws}/logicalModel` | yes |
| date-dataset | `ldm/date_instances/` *(verify)* | `datasets/` (`type: date`) | logicalModel | yes |
| metric | `analytics_model/metrics/` | `metrics/` | analyticsModel | yes |
| visualization | `analytics_model/visualization_objects/` | `visualisations/` | analyticsModel | yes |
| dashboard / tab / widget / drill | `analytics_model/analytical_dashboards/` | `dashboards/` | analyticsModel | yes |
| filter-context | `analytics_model/filter_contexts/` | inlined in `dashboards/*.yaml` | analyticsModel | yes |
| attribute-hierarchy | `analytics_model/attribute_hierarchy_objects/` | `attributeHierarchies/` | analyticsModel | yes |
| plugin | *(verify)* | `plugins/` | analyticsModel | *(verify)* |
| filter-view | unknown | unknown | unknown | unknown |
| report (AI publisher) | unknown | unknown | unknown | unknown |
| ai-memory | — | — | workspace/org AI memory endpoints | **no** |
| ai-knowledge-doc | — | — | knowledge documents API (multipart) | **no** |
| ws-description | — | — | workspace entity `description` | no |
| wdf-definition / wdf-setting | — | — | `/api/v1/layout/workspaceDataFilters` (S4 `api/workspace-data-filters.json`) | no |
| udf | — | — | `.../workspaces/{ws}/userDataFilters` (S4 `api/user-data-filters-*.json`) | no |
| user / group / user-assignment | — | — | entities + permissions (S4 `structure.json`) | no |
| agent | — | — | `/api/v1/layout/agents` (S4 `api/agents.json`) | no |
| user-setting | — | — | `/api/v1/entities/users/{id}/userSettings` (S4 `api/user-settings.json`) | no |
| ws-setting / custom-app-setting / theme | — | — | entities (S4 `api/themes.json` for theme) | no |

"verify" / "unknown" cells get filled from findings, not assumed.

## Added types

| Type | Added in | Description |
|---|---|---|
| — | | |

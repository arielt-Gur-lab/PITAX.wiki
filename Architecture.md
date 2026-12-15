# Architecture

## Repository layout (high level)

```text
PITAX/
├── app.R                         # small entry point only
├── R/
│   ├── app/bootstrap.R           # packages, constants, source order
│   ├── ui/                       # components + app_ui
│   ├── server/                   # composition + stages/
│   ├── domain/                   # assignment, consensus, multilocus, sanger
│   ├── services/                 # external integrations (e.g. taxonomy)
│   └── export/                   # shared export catalog, plan, writers, dialog
├── www/                          # CSS, JavaScript, logo
├── tests/                        # unit, integration, contracts, fixtures
├── templates/
├── scripts/
├── docs/
├── CHANGELOG.md
├── VERSION.txt
├── run_app.bat
└── run_tests.bat
```

## Responsibility rules

| Area | Rule |
| --- | --- |
| `app.R` | No feature logic—load modules and start Shiny |
| `R/app/bootstrap.R` | Load order and constants; no algorithms |
| `R/ui` | Presentation structure; not scientific source of truth |
| `R/server` | State, observers, downloads; pure testable logic belongs in domain/service |
| `R/domain` | No network calls |
| `R/services` | External integrations and service-dependent interpretation |
| `R/export` | Serialization and formats; do not reinvent the data model |
| `www` | Only place for static CSS/JS; avoid large inline blocks in app UI |
| Fixtures | Keep required fixtures under `tests/fixtures` (force-add AB1 when needed) |

## Load order

`source()` order in bootstrap is intentional: early modules define functions later ones use. `PITAX_SERVER_MODULES` in `app_server.R` is likewise mandatory—state/helpers before dependent observers. Reorder only after full test suite + startup check.

Documented technical debt: duplicate helpers (`wrap_sequence`, `clean_fasta_name`, `make_fasta`) in `core_sanger.R` and `export_tools.R`; after bootstrap the **export** versions win. Unify later under a shared module with byte-for-byte FASTA tests—do not delete one casually inside an unrelated feature.

Prefer `plotly::plotlyOutput` / `plotly::renderPlotly` style qualification over bare `library(plotly)` shortcuts that risk startup namespace failures.

## Sources

- `docs/PITAX_MASTER.md` §10

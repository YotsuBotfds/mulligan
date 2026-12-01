# Durable context index

Existing docs stay where they are. Read the one whose trigger matches your task.

## Reference
- [docs/BUILD_SCRIPT_README.md](../BUILD_SCRIPT_README.md) — read before running or changing `build.sh`.
- [docs/GUIDE_TEMPLATE.md](../GUIDE_TEMPLATE.md) — read when writing or restructuring a guide.
- [docs/README_TAXONOMY.md](../README_TAXONOMY.md), [docs/TAXONOMY_REPORT.md](../TAXONOMY_REPORT.md) — read when changing categories or tags.
- [data/README.md](../../data/README.md) — read when editing the skill data files.

## Plans and audits
- [docs/IMPROVEMENT_PLAN.txt](../IMPROVEMENT_PLAN.txt), [docs/IMPROVEMENT_PLAN_EXECUTION_ORDER.txt](../IMPROVEMENT_PLAN_EXECUTION_ORDER.txt) — read when picking up improvement work.
- [docs/GUIDE_A11Y_AUDIT.md](../GUIDE_A11Y_AUDIT.md), [docs/SECURITY_A11Y_EXECUTION_SUMMARY.md](../SECURITY_A11Y_EXECUTION_SUMMARY.md) — read when working on accessibility or security fixes.
- [docs/SPREADSHEET_AUDIT.md](../SPREADSHEET_AUDIT.md) — read when touching `spreadsheets/` or `data/spreadsheets/`.
- [docs/REFACTOR_COMPLETE.md](../REFACTOR_COMPLETE.md) — read when you need the history of splitting the original single-file app.
- `docs/archive/` — historical summaries of finished features; read only when tracing why a feature exists.

## Gotchas
- Many files under `docs/` and `docs/archive/` (for example `docs/QUICK_REFERENCE.md`, `docs/BUILD_SCRIPT_README.md`) cite sandbox paths under `/sessions/…`; read them as repo-relative paths (evidence: `git grep -l /sessions/ -- docs`). verified 2026-12-01
- `deploy.yml` and `jekyll-gh-pages.yml` both publish GitHub Pages from `main` (evidence: `.github/workflows/`). verified 2026-12-01

# mulligan

The Zero to Hero Survival Compendium: an offline-first PWA of HTML survival and rebuilding guides, interactive tools and JSON data, built with vanilla JS and a few Node scripts. Treat it as maintenance until the owner says otherwise. Setup and background: [README](README.md).

## Layout
- `index.html`, `sw.js`, `manifest.json` — app shell, service worker, PWA manifest; `sw.js` is rewritten by `npm run build:cache`
- `js/` — app modules; `js/dist/` is minified output written by `npm run build:js`
- `css/main.css` — styles; `css/main.min.css` is output of `npm run build:css`
- `data/` — guide, skill, glossary and search-index JSON ([data/README.md](data/README.md) describes the skill files); `data/spreadsheets/` holds JSON conversions of the `.xlsx` files in `spreadsheets/`
- `scripts/guide-template.html` — the guide template used by `npm run new-guide`

## Commands
Run from the repo root. CI (`.github/workflows/ci.yml`) runs `npm ci`, then these in order:
- Build: `npm run build`
- Minify CSS: `npm run build:css`
- Test: `npm test`
- Validate HTML and data: `npm run build:validate`
- Bundle size budgets: `npm run check-sizes`
- Core shell validation and service-worker version bump: `npm run build:cache` (runs `build.sh`)

Other scripts: `npm run build:js` (minify `js/` into `js/dist/`), `npm run new-guide` (scaffold a guide), `npm run dev` (static server on port 8000), `node scripts/build-search-index.js` (rebuild `data/search-index.json`).

## Rules
- `npm run build:cache` validates the existing `CORE_CACHE_URLS` list and bumps `CACHE_VERSION` in `sw.js` on success. Edit the list explicitly if the core shell changes and run it after adding, removing or renaming guides, tools or data files.
- A new guide needs both its HTML file in `guides/` and an entry in `data/guides.json`.
- Adding a guide category touches several files that must stay in sync; follow `.skills/new-topic/new-topic/SKILL.md`.
- Don't hand-edit `js/dist/` or `css/main.min.css`; regenerate them.
- `make clean` deletes every `*.min.css` and `*.min.js`, including the tracked `css/main.min.css`.
- Two workflows deploy GitHub Pages on push to `main` (`deploy.yml` and `jekyll-gh-pages.yml`); check with the owner before changing either.
- Work on a branch; never commit to `main` directly.

## Memory
- Durable context index: [docs/memory/README.md](docs/memory/README.md)
- Plans: [docs/IMPROVEMENT_PLAN.txt](docs/IMPROVEMENT_PLAN.txt) · Changes: [CHANGELOG.md](CHANGELOG.md)
- At handoff, record branch, commit, checks run and the first next action in the PR description.

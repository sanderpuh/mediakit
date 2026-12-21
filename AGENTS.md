# MediaKit project instructions

## Project principles

- Preserve the existing website, design, content and functionality. Keep changes focused and minimal.
- Do not redesign or modernize the site unless explicitly requested.
- Preserve `CNAME`, the configured domain, GitHub Pages deployment and existing GitHub Actions workflows.

## Architecture and data

- `index.html` is the main entry point. It loads `races.js` for the race log and uses inline CSS and JavaScript.
- `ranking/index.html` loads `ranking/events.js` for configuration and `ranking/ranking.js` for scoring and rendering. It fetches the competition index and results from `data/`.
- `links/` contains the links page and `drippuh-prints/` redirects visitors to Printables.
- Keep manually maintained `races.js` and `data/manual-events.json` separate from generated competition JSON and `data/index.json`. `scripts/update-data.mjs` exports FPVScores results and merges manual events into the generated files.
- Do not overwrite or regenerate manually maintained data without explicit permission. Preserve race history, rankings, links and media assets.
- Maintain the static-site architecture. Avoid unnecessary frameworks, dependencies and build steps.

## Development and verification

- Inspect existing code and data before editing. Keep documentation consistent with the implementation.
- Prefer the existing static serving method. From the repository root, run `python -m http.server 8000` and open `http://localhost:8000/`.
- For website changes, check affected pages and functionality in a browser, including navigation, race information, rankings, links and media sections when relevant.
- Only report browser checks that were actually performed. Preserve external integrations and remotely hosted resources.
- The data update script writes generated JSON and uses network access. Run it only when the task authorizes a data refresh.

## Git and safe development

- Preserve existing user changes. Inspect Git status before editing and review the complete Git diff before finishing.
- Never commit, push, merge or switch branches without explicit permission.
- Never delete, rename or reorganize project content without explicit permission.
- Do not use multiple agents.

# TQQQ on Real Prices: data

Data files for the public site https://dimichgh.github.io/tqqq-real-prices/ (repository dimichgh/tqqq-real-prices). The site's page fetches them from https://dimichgh.github.io/tqqq-real-prices-data/ on demand, only for the choices a visitor picks.

- Files sit in versioned folders (`d1/`, then `d2/`, …); a folder never changes once published, so a page never mixes old and new files.
- Each version folder has its own `manifest.json`, with every file's size and SHA-256. The page names the version and the manifest's SHA-256 it was built with, and uses a file only when it matches. A file that does not load leaves the page on its own runs (Fresh start, money added each quarter).
- `d1/` holds the period tool's Warm start and Each April runs: `wq/` (Warm, money added each quarter), `af/` (Fresh, each April), `wa/` (Warm, each April); the runs with no limit on a call sit in each set's `n/`.
- History is squashed now and then to stay under GitHub Pages' size limits.

Not investment advice. Results are backtests on real prices, not a forecast.

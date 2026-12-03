# RD9-site

The public website for RD9 Automotive (Porsche and prestige specialists), live at https://www.rd9.co.uk. A single-page Jekyll site styled with Tailwind, deployed to GitHub Pages by `.github/workflows/site-pipeline.yml`. The repo is **public**.

The shared process standard (the `process` skill in agent-tooling) governs issues, labels, docs and the friction log. This file only adds what is specific to this site.

## Build and check

- `bundle install`, then `bundle exec jekyll serve` (http://localhost:4000). `bundle exec jekyll build` must pass before a PR; there is no test suite.
- Check changed sections on a phone-sized viewport as well as desktop: most visitors are on iOS Safari.

## Rules for every change

- **Never push to `main`.** Every push to `main` builds and deploys the live site. Work on a branch and open a pull request, ready for review; Liam merges.
- **Prices are generated.** Everything between `<!-- BEGIN:PRICE_LIST -->` and `<!-- END:PRICE_LIST -->` in `index.html`, and `_data/prices.json`, is rewritten from a Google Sheet by `scripts/build_prices.py` (nightly and on every push). Never edit them by hand; change the sheet or the script. The bot commits price updates straight to `main`, so rebase before pushing a branch.
- **Mobile layout.** Follow `.claude/rules/ios-safari-layout.md` (viewport units, safe areas) when touching layout.
- **Published files.** Jekyll copies any root file it does not exclude onto the live site. Add new non-site files (docs, notes, configs) to `exclude` in `_config.yml`.
- **Business content.** Prices, services, opening hours and contact details are the business's own; change them only when asked.
- **Writing:** British English, no em dashes, in content, issues, PRs and comments.

## Issues

Follow the `process` skill.

- **Type:** `bug`, `feature`, `tech-debt`.
- **Area:** `content` (copy, services, images), `prices` (the sheet sync, `scripts/`, the workflow).
- **State:** `needs-liam`, `blocked`, `urgent`.
- **Milestones:** `Later` only; the site deploys continuously.

## Where everything lives

| Path | What |
| --- | --- |
| `index.html` | The whole site (sections: nav, hero, services, prices, about, contact) |
| `_layouts/default.html` | Page shell: head, meta, Tailwind, scripts |
| `_data/prices.json`, `scripts/build_prices.py` | Generated price data and the script that builds it |
| `.github/workflows/site-pipeline.yml` | Nightly price sync, build and deploy, plus the schedule keep-alive |
| `icons/`, root images | Favicons, web clips and Open Graph images |
| `docs/INDEX.md` | Every doc, including the [process decision](docs/decisions/2026-12-03-claude-native-process.md) |

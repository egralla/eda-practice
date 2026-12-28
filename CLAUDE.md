# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This is a personal learning repository (`eda-practice`). Its current content is a Quarto website about Jonas Salk.

## Commands

Run from `salk-website/`:

```sh
quarto preview                # live-reloading local server
quarto render                 # build the whole site into ../docs
quarto render vaccine.qmd     # build a single page
```

Rendering needs R with `ggplot2`, `knitr` and `rmarkdown` (for the chart in `vaccine.qmd`). There are no tests or linter; verify changes by rendering and viewing the pages.

## Architecture

- `salk-website/` is the source; `docs/` is generated output (`output-dir: ../docs`) that is committed for GitHub Pages. Never edit `docs/` by hand. After changing source, re-render and commit `docs/` along with it, or the published site will not change. Keep `docs/.nojekyll`.
- `_quarto.yml` holds the navbar (a new page must be added there) and site-wide defaults, including hiding code, warnings and messages.
- `index.qmd` uses `page-layout: custom` and is built from raw HTML plus fenced divs (`.hero`, `.band`, `.figures`, `.pages`). Their styles, and those for `.pull` and `.timeline` used on other pages, are all in `theme.scss`.
- The hero illustration is hand-written SVG in `images/_vials.html`, pulled into `index.qmd` with `{{< include >}}`.

## Content consistency

- Only the chart reads `data/us-polio-cases.csv`. Figures from it are also typed by hand into the headline numbers in `index.qmd` and the `fig-alt` text in `vaccine.qmd`; update these together.
- Facts repeat across `life.qmd`, `vaccine.qmd`, `institute.qmd` and `timeline.qmd`, so a correction may be needed in more than one page.
- External references are collected in `sources.qmd`; add to it when introducing new factual claims.

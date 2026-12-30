# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
quarto preview            # live preview of the site
quarto render             # render the whole site into docs/
quarto render index.qmd   # render a single page
```

There are no tests or linters.

## Site setup

This is a Quarto website, configured in `_quarto.yml`. `index.qmd` is still the Quarto placeholder page and there is no workshop content yet.

- `docs/` is the local render output. It is gitignored: never commit it or edit it by hand.
- Every push to `main` triggers `.github/workflows/publish.yml`, which renders the site and publishes it to the `gh-pages` branch, served by GitHub Pages. Never edit `gh-pages` by hand.
- The workflow does not install R. Pages with R code must be rendered locally, and the updated `_freeze/` committed together with the `.qmd`; otherwise the workflow fails. If `_freeze/` has merge conflicts, resolve the `.qmd` and render that page again.
- Every `.qmd` file is rendered, but a new page only appears in the navbar if it is added under `website: navbar` in `_quarto.yml`.
- `execute: freeze: auto` re-runs a page's code only when its source file changes. Changes in data or in sourced R scripts do not trigger a re-run on a full `quarto render`; render that page on its own to refresh it. Results are stored in `_freeze/`, which appears once pages contain executable code.
- Authors and HTML options are shared by all pages through `_quarto.yml`. The theme list includes `brand`, but there is no `_brand.yml` yet.

## Source of the workshop plan

The sections below come from the organisers' [planning notes](https://docs.google.com/document/d/1WqxVC1InMzyn5UPtyH8P0mg9oLoitJO3EszM9fh8d7Q/edit) (in Italian, brainstorming style). Treat them as intent, not as final decisions.

## Goal

Materials for a hands-on data visualization workshop in R, about 3 hours long. It should be practical more than theoretical: participants should leave able to choose the right plot for their kind of data, and ideally with a reusable plotting function of their own that they can reload for each new dataset.

Participants' knowledge of R varies. Expect to need a short introduction to ggplot2 and to writing R functions, and some people will have to install R.

## Planned structure

**Before the workshop: a form** asking about R knowledge and for a sample of the participant's data (or a plot to start from) with a short description. The sample only has to be representative, with private information removed.

**Theory (~1.5 h)**, supported by a written handout containing both theory and exercises:

- The main plot types, what information each conveys, and when to use which
- How much information to put in a plot, and the tradeoff with its message
- Right vs wrong: critiquing example plots
- Model estimates vs descriptives (see below)
- Basics of ggplot2, patchwork, ggeffects and flexplot (for interactions between 3 continuous variables), plus a quick tour of a few other useful packages
- Limits of jamovi and JASP for customised graphics

**Practice (~2 h)**, in groups of 3-4 people (5 at most):

- Start from text + data and build plots that make every aspect of the data visible
- Start from an existing plot (published, with its reference, or made by the organisers) and recreate or simplify it, also looking at what GPT does when given the plot
- Plot models with interactions and covariates using ggeffects, discussing what is useful to plot
- Recreate a meta-analysis forest plot in ggplot2
- Possibly work on participants' own data, and a mini presentation with a prize for the best plot

## Key teaching point: model estimates vs raw data

Examples and exercises should be consistent with this:

- Raw condition means and model estimates can differ. For example, if a 2x2 or 3x2 design has an interaction in the raw means but the model omits it, the plotted estimates will not match the raw means.
- Overlaying raw data on model predictions can be misleading, so it is not always appropriate. Always make clear whether a plot shows descriptives or predictions.

## AI use in the exercises

Participants may use GPT, but at most 3 times. They must know what to ask for, understand what the result does, and be careful about data privacy.

## Reference material

The notes point to these lectures for the practical part:

- <https://stat-teaching.github.io/psychometrics4neuroscience/scripts-lectures/2025-03-28.html>: introduction to the dataset, for the text + data exercise
- <https://stat-teaching.github.io/psychometrics4neuroscience/scripts-lectures/2025-03-31.html>: example of what participants could also produce

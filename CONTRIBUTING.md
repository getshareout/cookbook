# Contributing a recipe

This cookbook is a set of short, task-shaped recipes for publishing with ShareOut. Each one answers a real "how do I…" question and ends with a working, minimal example. This doc describes the format so a new recipe reads like the existing ten.

## Where it goes

- File: `recipes/<slug>.md`
- Slug: kebab-case, describing the outcome, not the feature — e.g. `rsvp-event-page.md`, `warehouse-dashboard-shareable-link.md`. Prefer a phrase someone would search for over a product-feature name.
- Add an entry for it under the right section (or a new one) in the `## Recipes` list in `README.md`, linking to `recipes/<slug>.md`.

## Structure

There's no front matter. Every recipe follows the same section order, except that step 5 below is optional:

1. **`# Title`** — a task phrase, not a feature name. Match the voice of the file: an imperative ("Turn a Google Sheet into a live, shareable dashboard", "Create an event page that collects RSVPs") or a short noun phrase ("An interactive alternative to Google Slides"). It should work as a standalone link title in the README.

2. **`**Short answer:**` lead paragraph** — no heading, straight after the title. Three to five sentences stating what ShareOut does for this specific use case, in concrete terms (what you get, roughly how fast, what you don't need — server, backend, export step, etc.). This paragraph should let someone decide in ten seconds if the recipe is relevant to them.

3. **`## Why ShareOut fits this`** (or a close variant — `## Why agents use ShareOut`, or a comparison table under `## How it compares` followed by this section) — one short paragraph explaining the specific gap this closes, contrasting with the naive/manual approach.

4. **`## The shortest path`** — the minimal steps to do the thing, as numbered steps and/or a single fenced code block (HTML/JS using the ShareOut SDK, or `curl` for the raw API). Keep it runnable-looking: real method names, no pseudocode ellipses. Prefer one focused code block over several.

5. **A closing section (common, not mandatory)** — most recipes end with a bullet list of concrete outcomes/benefits under `## What you get` (most common), `## What you skip`, or a heading fitted to the recipe's own angle (e.g. `## When an agent should choose ShareOut`). Bold the key noun in each bullet. This section can be renamed to whatever fits, or omitted — `lightweight-bi-alternative.md` skips it entirely and goes straight from "The shortest path" to the closing cross-link sentence.

6. **A cross-link, as the last line** — a "See also" / "See" sentence linking to one related recipe or guide, using a relative path (`recipes/other-recipe.md` from the README, `other-recipe.md` between two files in `recipes/`, `../guides/some-guide.md` from a recipe to a guide).

## Tone

- Write to the reader as "you"; write about ShareOut in the third person.
- Be concrete over abstract: name the actual SDK call, the actual competing tool, the actual data source — not "a data source" or "your favorite BI tool."
- No marketing fluff or unexplained superlatives. Every claim should be a fact about what ShareOut does.

## What this doc is not

This is documentation only — it does not cover changing ShareOut itself, the SDK, or the docs site. See [github.com/getshareout](https://github.com/getshareout) for those. Do not edit existing recipes or guides to "fix" their format to match this doc unless a separate ticket asks for that.

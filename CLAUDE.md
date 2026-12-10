# CLAUDE.md

Guidance for AI assistants working in this repository.

## Current state

As of this writing the repository is a **fresh scaffold**: the only tracked
file besides this one is `README.md` (a single heading), from one
"Initial commit" on `main`. There is no source code, build tooling,
package manifest, tests or CI yet.

Before you act on anything below, check what exists now
(`git ls-files`, `git log --oneline`): if the repository has grown, update
this file so it describes the real structure, not the planned one.

## Project purpose

`odin-landing-page` is, by its name, the **Landing Page** project from
The Odin Project's Foundations curriculum: a static, single-page website
built from scratch with plain HTML and CSS to practise layout with
**Flexbox**. It is a learning project, so the code should stay simple
and readable, and the owner should be able to understand every line.

## Expected structure

No files exist yet; this is the conventional layout for this project.
Follow it unless the owner chooses otherwise.

```
odin-landing-page/
├── index.html      # The single page (header, hero, info, quote, call to action, footer)
├── styles.css      # All styling, linked from index.html
├── images/         # Image assets referenced by the page (optional)
├── README.md       # Short project description / reflection
└── CLAUDE.md       # This file
```

## Development workflow

- **No build step and no dependencies.** Open `index.html` in a browser,
  or serve the folder (`python3 -m http.server`) to preview.
- **No test suite.** Verify changes by viewing the page; in this cloud
  environment Playwright and Chromium are pre-installed if a screenshot
  check is useful.
- **Deployment**, if wanted, is typically GitHub Pages from `main`
  (repository root). Don't set it up unless asked.

## Conventions

- **Plain HTML5 and CSS only.** No frameworks (Bootstrap, Tailwind),
  preprocessors or JavaScript unless the owner asks: the exercise is to
  write layout by hand.
- **Flexbox for layout.** Avoid CSS Grid, floats and absolute
  positioning for the main layout; Flexbox is the skill being practised.
- **Semantic markup**: `<header>`, `<main>`, `<section>`, `<footer>`,
  a single `<h1>`, ordered headings, `alt` text on every image.
- **Readable CSS**: two-space indentation, class selectors with
  descriptive kebab-case names (`.hero-text`, `.info-card`), related
  rules grouped by page section, colours and fonts kept consistent
  (CSS custom properties on `:root` are fine).
- **Assets**: keep images in `images/`, use relative paths, and keep
  file sizes small. Credit third-party images in the README.
- **Keep it a learner's project**: prefer small, explained changes over
  large rewrites, and don't add tooling (linters, bundlers, package.json)
  unless requested.

## Git

- `main` is the default branch. Work on the branch you were assigned
  and commit there; don't push to `main` or open pull requests unless
  asked.
- Write short, imperative commit messages (`Add hero section`,
  `Style footer with flexbox`). Make small, focused commits.

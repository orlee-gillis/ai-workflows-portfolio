# CLAUDE.md

Context for any Claude Code session in this repo. Keep it short; update it when the layout or rules change.

## What this repo is

Orlee Gillis's AI workflows portfolio: business case studies on AI workflows, written for business readers. It is a static HTML site published with GitHub Pages from the root of `main`. It is separate from the Ridgeline technical docs site (the `ridgeline-docs` repo) and from the study-plan repo (`docs-as-code`).

There is no build step and no package manager. Each page is a plain `.html` file with its own inline CSS and JS.

## Layout

- `index.html`: the home page, titled Work samples. It lists the churn-risk case study and the docs link checker script. Add a card only when a sample is built.
- `drafts/`: pages not ready for visitors, so they are not published from the site root. This holds the about page, the design-system previews, and the governance and cloud-alert case studies. Move a page back to the root when it is ready.
- `case-studies/churn-risk/`: the only published case study (`index.html` and `ai-evals.html`).
- `case-studies/churn-risk/illustration.html`: the animated 8-step churn-risk walkthrough. It loads its images from `case-studies/churn-risk/logos/`. Keep that folder next to the page.

## Rules

- **Fictional data.** All Ridgeline data is fictional. Figures marked as assumptions or demo data are not measured results. Never add real employer or customer content, real people's details, or real tickets.
- **Branch and pull request.** Work on a branch and open a pull request. Merge only when asked. Never commit directly to `main`.
- **No secrets.** Never commit API keys, tokens or credentials.
- **Logos.** Use the files in the case study's `logos/` folder, with relative paths. Check how a new logo looks on a white background; some marks are white or very small by default.

## Style

- Plain words, written for business readers. Define a technical term the first time it appears.
- Colors and type follow the existing pages: IBM Plex Sans and IBM Plex Mono, text `#292A2E`, secondary text `#505258`, accent blue `#1868DB`, borders `#DDDEE1`, light fill `#F0F1F2`. Reuse the tokens at the top of each page rather than adding new colors.
- Pages must work at phone width (about 390 px) with no sideways scrolling, and must respect `prefers-reduced-motion` (animated pages show their final state without animation).

## Checking a change

There is no test suite. Open the page in a browser, or take Playwright screenshots at about 1000 px and 390 px wide, and let any animation run once. After a merge, GitHub Pages takes a minute or two to update; add `?v=<number>` to the URL to get past the cache.

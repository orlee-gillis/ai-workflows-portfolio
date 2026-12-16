# Design system

The look of the AI workflows portfolio, collected on 2026-12-02 from values already used in the pages. The pages still carry their own copies of these values. This folder is the reference, so a design tool or a new page can start from it.

- `tokens.css`: colors, type sizes, radii and spacing as CSS variables.
- `preview/`: four pages that show the tokens and the main patterns. Open them in a browser, or give the folder to a design tool.
  - `colors.html`, `type.html`, `components.html`, `step-flow.html`

## Rules the pages follow

- Font: IBM Plex Sans for text, IBM Plex Mono for numbers and scores. Load both from Google Fonts.
- Color means something. Blue (`--accent`) is for links, step numbers and the active state. Orange (`--warn`) marks anything drafted by AI. Green (`--approved`) marks anything a person approved. Red (`--error`) marks high urgency. Don't use these colors for decoration.
- An AI draft always shows its status ("needs approval") until a person approves it. Keep that visible in any new design.
- Shape: 12 px radius for cards and tiles, 8 px for boxes inside them, fully round for pills and chips.
- Pages work at phone width (about 390 px) with no sideways scrolling. Animated pages show their final state when `prefers-reduced-motion` is on.
- All Ridgeline data is fictional. Anything that is an assumption or demo data is labeled that way.

## What is not here

Logos stay with the case study that uses them (`case-studies/churn-risk/logos/`). They belong to other companies and are used only to show where data comes from.

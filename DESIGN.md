# DESIGN.md

How the AI workflows portfolio looks and why. Read this before you add or change a page. This file explains the design rules and colour values used across the site. For the full design system documentation (including tokens and component previews), see the [`docs-as-code` repository](https://github.com/orlee-gillis/docs-as-code).

Last updated 2026-12-06. The values were collected on 2026-12-02 from the pages as they are. The pages still carry their own copies of the values, so if a page and `tokens.css` disagree, fix the page.

## What the site is for

Business case studies on AI workflows, for business readers. The design has one job: let a reader see, at each step, what a machine did and what a person decided. That is what makes it an AI design system and not just a style guide (see "The AI design system" below).

## Colour

Light theme only. Dark mode is not decided.

| Token | Value | Meaning |
|---|---|---|
| `--bg`, `--surface` | `#FFFFFF` | Page and card fill |
| `--muted` | `#F0F1F2` | Tiles, chips, placeholders |
| `--border` | `#DDDEE1` | Card borders and dividers (decorative only) |
| `--border-strong` | `#8C8F97` | Dashed placeholders, toggle outline |
| `--text` | `#292A2E` | Body and headings |
| `--text-2` | `#505258` | Secondary text |
| `--accent` | `#1868DB` | Links, step numbers, active state |
| `--warn` | `#9E4C00` | Drafted by AI, medium urgency |
| `--approved` | `#5B7F24` | Approved by a person, low urgency |
| `--error` | `#AE2E24` | High urgency |

Rules:
- **One colour, one meaning.** Do not use blue, orange, green or red for decoration.
- **Colour is never the only signal.** Every coloured element also carries text, such as "Waiting for approval".
- **Text on a coloured fill needs a checked pair.** White on the blue, red and green fills passes (4.7:1 to 5.2:1). White on a warning fill fails (1.6:1), so warning fills take dark text. Ratios are from `ai-workflow/design-system/portfolio-design-system.md` in `docs-as-code`, calculated 2026-12-01 with the WCAG formula; other pairs are not checked.
- The card border (1.4:1 on white) is decoration. Form controls use `--border-strong` (3.4:1).

## Type

- **IBM Plex Sans** for text and headings. **IBM Plex Mono** for scores, counts and IDs. Load both from Google Fonts.
- Sizes: 12, 14, 16, 18, 20, 24, 28, 36, 40, 48 px. Weights: 400, 600, and 700 for small caps labels only.
- Sentence case everywhere. Small caps labels (chips, tags) use uppercase with 0.06em tracking.
- Numbers lead: a score or count is the largest type in its block.

## Shape and spacing

- Radius: 12 px for cards and panels, 8 px for boxes inside them, fully round for pills and chips.
- Spacing steps: 4, 8, 12, 16, 24, 32, 48, 64 px.
- Depth comes from a 1 px border. A shadow is used only to lift the active tile in an animation.
- No gradients.

## The AI design system

Five rules that every page follows. They are the part of this system that is specific to AI work.

1. **Say who did it.** Content is one of four kinds, and the page says which: *source* (read from a system), *scored* (fixed rules, same input gives the same output), *drafted* (written by Claude) or *approved* (a named person accepted it). Today this is done with the orange left rule and tag on AI drafts, and a green "Approved by" pill.
2. **Keep the person visible.** An AI draft shows its status ("Waiting for CSM approval") until a person approves it. Anything that reaches a customer or changes a record shows who approves.
3. **Show gaps, don't hide them.** Missing, unmatched or assumed data is named ("Unmatched", "Not enough data", "ASSUMPTION") and drawn outlined, never filled like a result.
4. **Motion explains a process.** Each animation maps to a real step. With `prefers-reduced-motion` on, show the final state with no movement, and make sure the reader loses no information.
5. **Label what is not real.** All Ridgeline data is fictional. Demo figures and assumptions are labelled as such on the page, next to the number.

### Components that carry these rules

These components implement the five rules above and are used consistently across all case studies.

| Component | Used for | Rule it carries |
|---|---|---|
| Urgency pill | High, medium, low (red, orange, green fill) | 1 |
| Status pill | "Waiting for approval", then "Approved by" | 2 |
| Draft block | Orange left rule, uppercase tag | 1, 2 |
| Source tile | Active tile lifts and gets a blue border; inactive is muted | 4 |
| Step flow | Numbered steps in blue, one connector each | 4 |
| Assumption marker | Outlined, never filled | 3, 5 |

### Proposed, not built

`ai-workflow/design-system/ai-native-design-system.md` in `docs-as-code` is a v0.2 draft that goes further: four provenance badges (SOURCE, SCORED, DRAFTED, APPROVED), a coloured "lineage strip" down the edge of a content block, a DRAFTED · EDITED marker, and a four-step approval bar (Draft, Reviewed, Approved, Sent). It is dark-themed with Manrope type, so it does not match this site. Its ideas are candidates for this one; its colours and fonts are not in use. Nothing from it is on a live page yet.

## Page rules

- Pages work at phone width (about 390 px) with no sideways scrolling.
- Each page is one `.html` file with its own inline CSS. There is no build step.
- Logos stay in the case study's `logos/` folder, used only to show where data comes from. Check each on a white background.
- Never add real employer or customer content.

## Not decided

- Dark mode.
- Icon set and style.
- Whether to keep Atlassian-derived blue as the accent before launch.
- Which of the proposed provenance components to build first.
- Contrast for pairs not listed above has not been checked.

# Mind — Wins & gratitude look-back

UI direction for a small Mind home section that surfaces existing journal `win` and `grateful_for` lines as a quick mood boost. Spec and ticket: [`docs/vertical_slices/mind_wins_gratitude/`](../../vertical_slices/mind_wins_gratitude/README.md).

Chrome (charcoal bar, coral accents, warm page `#f5f3f0`, white cards) matches `docs/brand_style_guide.md`. Reuse existing tokens. Sample dates and copy in the images are **fixture content** — do not ship hard-coded values or any “Mockup” pill.

| File | What it is |
|------|------------|
| [`hybrid-ac-direction.jpg`](./hybrid-ac-direction.jpg) | **Approved direction (2026-12-17).** Horizontal day cards (easy to scroll past on Mind) with a light timeline rail + coral dots, and Win / Grateful lines on each day. Build from this. |
| [`design-options-abc.jpg`](./design-options-abc.jpg) | **Decision record.** Three early options compared: A vertical timeline, B dense scroll strip, C horizontal day cards. Chosen path is A’s look inside C’s shape → `hybrid-ac-direction.jpg`. Do not build pure A or pure B. |
| [`early-vertical-concept.jpg`](./early-vertical-concept.jpg) | **Earlier concept only.** Single vertical “Wins & gratitude” list on Mind. Superseded by the hybrid. Useful as context for why a tall vertical list was rejected for scroll UX. |

## How to read the hybrid

- Section title: **Wins & gratitude**. Short supporting line is fine (sample uses “A quick look back”).
- Placement on `/mind`: after this week’s intention, before Recent entries (see ticket). Fixed section height so Mind stays skimmable.
- One day per card. Peek the next card so horizontal swipe is obvious.
- Show a card only when that day has a non-null `win` and/or `grateful_for`. Skip empty days.
- Card height should stay stable when a day has one line vs two (win + grateful).
- Labels match journal copy: **Win** / **Grateful** (or the full journal labels if that reads clearer in implementation — ticket governs).
- Not a `/mind/wins` route, not Slice 7 structured `wins` / `life_events` tables, not a gratitude streak.

## How to read A / B / C

- **A** — strongest reflective look; too tall to sit mid-page on Mind.
- **B** — densest skim; least “special,” rejected as the primary direction.
- **C** — best scroll-past UX; needs the timeline accent from A so it does not feel like a generic carousel.

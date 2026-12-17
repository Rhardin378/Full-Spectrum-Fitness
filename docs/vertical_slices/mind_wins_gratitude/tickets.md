# Mind — Wins & gratitude look-back

GitHub issue: [#106](https://github.com/Rhardin378/Full-Spectrum-Fitness/issues/106). Spec: [`README.md`](./README.md). Mockups: [`docs/mockups/mind_wins_gratitude/`](../../mockups/mind_wins_gratitude/README.md).

Labels: `enhancement`, `frontend`, `UI`. Do **not** label as `slice-7` — this is not the structured Wins & Life Events milestone. Implement after the docs PR that lands these files is approved.

---

## Ticket MW.1: Mind Wins & gratitude look-back strip

**Type:** feature  
**Priority:** P1  
**Labels:** `enhancement`, `frontend`, `UI`

### Description

Add a small **Wins & gratitude** section on `/mind` that shows a scrollable history of the user’s journal wins and gratitude lines, one day per card, as a quick mood boost. Reuse existing `journal_entries.win` and `journal_entries.grateful_for`. No new tables, no `/mind/wins` route.

Direction locked 2026-12-17: horizontal day cards with a light timeline accent (coral rail + dots), not a tall vertical timeline and not a dense list-only strip.

### Scope

- UI on `MindHome` (`src/components/mind/mind-home.tsx` and any small presentational component you extract).
- Placement, top to bottom on `/mind`: … mood trend → intention card → **Wins & gratitude** → Recent entries.
- Approved mockup: [`hybrid-ac-direction.jpg`](../../mockups/mind_wins_gratitude/hybrid-ac-direction.jpg). Decision record for rejected options: [`design-options-abc.jpg`](../../mockups/mind_wins_gratitude/design-options-abc.jpg).
- Data: entries already fetched for Mind (or the same `listJournalEntries` window). Filter to rows where `win` and/or `grateful_for` is non-null. Newest `entry_on` first.
- Each card: date (same day formatting family as Mind history), then the non-null line(s) with a short Win / Grateful label. Skip null lines.
- Horizontal strip with a peek of the next card. Fixed section height so one vs two lines does not jump layout.
- Empty: if no qualifying rows in the loaded set, omit the whole section (preferred) or one calm, non-guilt empty line. No gratitude streak, no “log a win” nag.
- Recent entry cards keep showing win/grateful under the reflection when present (no regression).
- Tests: component coverage for filter (skip empty days), omit-when-empty, and stable rendering of one-line vs two-line cards. Follow existing Mind test style in `mind-home.test.tsx`.
- No migration. No weekly check-in field. No Slice 7 `wins` / `life_events` work.

### Acceptance criteria

- On `/mind`, when at least one loaded journal day has a non-null `win` or `grateful_for`, a **Wins & gratitude** section appears between the intention card and Recent entries.
- The section is a horizontal, swipeable (and keyboard-reachable) strip of day cards matching the hybrid mockup direction: timeline rail/dots + dated Win/Grateful lines.
- Days with both fields null do not get a card.
- Days with only one of the two fields show only that line.
- Section height does not jump when flipping between one-line and two-line cards.
- When no qualifying days exist in the loaded entries, the section is omitted (or shows only calm non-guilt copy — prefer omit).
- No new route, no wins page link, no schema change, no gratitude/win streak in the stat row.
- Existing Mind history cards still show win/grateful under the reflection when non-null.
- Unit/component tests cover the filter and empty behavior; lint, typecheck, and existing Mind tests pass.

### Dependencies

- Slice 2 Mind home and journal `win` / `grateful_for` columns (already shipped).
- Docs/mockups in this folder and `docs/mockups/mind_wins_gratitude/` (this PR).

### Suggested GitHub title

`[Mind] Wins & gratitude look-back strip on /mind`

# Mind follow-on — Wins & gratitude look-back

**Status:** Spec locked for implementation after docs PR review (2026-12-17).  
**Owner:** Ryan  
**Type:** Small Mind UI follow-on (not a new vertical slice milestone)

## Why

Journal already captures optional **One win today** (`journal_entries.win`) and **Grateful for** (`journal_entries.grateful_for`). On Mind those lines only appear buried inside Recent entry cards. A dedicated look-back strip makes the positive signal easy to re-read — a quick mood boost / positive reinforcement — without a new capture flow.

## Relationship to Slice 2 and Slice 7

| This work | Not this work |
|-----------|----------------|
| Surface existing `win` / `grateful_for` on `/mind` | New `wins` or `life_events` tables |
| Horizontal day-card strip on the Mind home | `/mind/wins` route or wins list page |
| Read-only look-back | Insights, AI, reminders, or a gratitude streak |

Slice 2 already stores the lines and shows them on history cards when non-null ([`slice_2_journaling_life_domains/README.md`](../slice_2_journaling_life_domains/README.md)). Slice 7 in [`tracking_setup.md`](../tracking_setup.md) remains the later structured Wins & Life Events milestone. This ticket does not start Slice 7.

## Approved UI direction

Mockups: [`docs/mockups/mind_wins_gratitude/`](../../mockups/mind_wins_gratitude/README.md).

**Build from** [`hybrid-ac-direction.jpg`](../../mockups/mind_wins_gratitude/hybrid-ac-direction.jpg): horizontal swipeable day cards with a light coral timeline rail + dots (A’s look inside C’s shape). Tall vertical timeline and dense list-only strip were considered and not chosen ([`design-options-abc.jpg`](../../mockups/mind_wins_gratitude/design-options-abc.jpg)).

## Product rules

1. **Data:** reuse `listJournalEntries` (or the entries already loaded for Mind). No schema change.
2. **Filter:** only days with non-null `win` and/or `grateful_for`. No empty cards.
3. **Order:** newest day first in the horizontal strip.
4. **Placement on `/mind`:** after This week’s intention, before Recent entries.
5. **Height:** fixed section height so swiping cards does not resize the page; one vs two lines on a card must not jump the section.
6. **Empty state:** if no filled win/grateful lines exist in the loaded window, omit the section or show one calm line with no guilt copy (no “you haven’t logged a win”). Prefer omit when empty.
7. **No streak** on gratitude/wins. Activity streak stays as today.
8. **Labels:** keep journal wording recognizable (`Win` / `Grateful` or the full “One win today” / “Grateful for” — pick one pair and use it consistently in the strip).
9. **Accessibility:** keyboard-reachable horizontal scroll; visible focus; do not rely on swipe alone.
10. **History cards unchanged:** Recent entries still show win/grateful under the reflection when present.

## Out of scope

- Weekly check-in gratitude field
- Slice 7 tables, feed, or life events
- Editing win/grateful from the strip (edit stays on the journal entry)
- Stat-row metric for wins count
- Push/email reminders

## Ticket

See [`tickets.md`](./tickets.md) and GitHub issue [#106](https://github.com/Rhardin378/Full-Spectrum-Fitness/issues/106). Implement after this docs PR is approved.

# Slice 3 — Workouts mockups

UI references for [`docs/vertical_slices/slice_3_workouts/`](../../vertical_slices/slice_3_workouts/README.md). Numbers, names, and any “Mockup” labels are **sample content**. Do not ship those hard-coded values.

Chrome (charcoal bar, coral welcome band, warm page, coral primary buttons) matches `docs/brand_style_guide.md`. Fitness Overview content remains [`../nov_2026_tickets/F-fitness-overview.png`](../nov_2026_tickets/F-fitness-overview.png) (OV.1).

Where a frame and the README disagree, the **Slice 3 README wins**.

## Option B (locked logging + Dec 1 design pass)

Phone frames for the locked day view + Track flow (D1), plus the Dec 1 pass for finish, picker, empty tab, templates, and Track details (D19/D22/D23/D34/D47).

### Logging

![Option B day view](./option-b-01-day-view.jpg)

**`option-b-01-day-view.jpg`** (updated Dec 1): day view with date pill, optional mood-before chips (D34), exercise cards with muscle chips, **group labels** (D47, e.g. Superset A), target line as `sets × reps · rest` only (tempo stays in the note — D22), PR trophy, cardio card, **+ Add exercise**, sticky **Finish workout**.

![Option B Track screen](./option-b-02-track.png)

**`option-b-02-track.png`**: strength Track — steppers, last-time prefill, RPE, warm-up, Add note, Save set / Clear, rest timer.

![Option B History tab and cardio Track](./option-b-03-history-and-cardio.png)

**`option-b-03-history-and-cardio.png`**: (a) per-exercise History tab; (b) cardio Track (time, distance, effort; no steppers or rest timer).

![Option B finish summary](./option-b-04-finish.jpg)

**`option-b-04-finish.jpg`**: finish summary — duration pre-fill (D23), optional session effort, optional mood-after (D34), optional Save as template, **Save & finish**.

### Picker, empty tab, templates, details

![Option B exercise picker](./option-b-05-picker.jpg)

**`option-b-05-picker.jpg`**: add-exercise sheet with search, muscle chips, fuzzy-duplicate warning, **Use existing** / **Create anyway** (D19), create custom (Strength/Cardio).

![Option B empty Workouts tab](./option-b-06-empty-workouts.jpg)

**`option-b-06-empty-workouts.jpg`**: honest empty Workouts tab (no sample history rows) + welcome **+ Log workout**.

![Option B templates](./option-b-07-templates.jpg)

**`option-b-07-templates.jpg`**: thin templates list — standalone workout **Start log**, program **Choose workout**, muted PDF import until 3.1.

![Option B Track details](./option-b-08-details.jpg)

**`option-b-08-details.jpg`**: Track details — **per dumbbell** load hint (D10) and open template-note popover with tempo text in the note (D22).

### Prior Option B PNG (day view)

`option-b-01-day-view.png` is the Nov 23 frame (tempo on the target line; no group labels). Prefer **`option-b-01-day-view.jpg`** above.

## Pre-lock desktop JPGs (reference only)

| File | What it is |
|------|------------|
| `workouts-tab-desktop.jpg` | Pre-lock Workouts tab with sample history. Prefer `option-b-06` / `option-b-07` for empty + templates. |
| `log-workout-desktop.jpg` | **Superseded** inline log. Use Option B day/Track frames. |
| `exercise-picker-desktop.jpg` | Pre-lock picker. Prefer `option-b-05-picker.jpg` (includes Create anyway). |

## How to read these

1. **Capture is Option B** (D1): day view, then Track at `?exercise=`. Save set saves immediately. No live session or stopwatch.
2. **+ Log workout** opens a new log for today. No start chooser (D15).
3. Group labels on the day log are **snapshots** (D47), not live template links.
4. Tempo belongs in the exercise note (D22), not the target line.
5. The Library tab stays coming soon. Picker search is the only library UI (D16).
6. Written README wins when it disagrees with an image.

## Mockup-only / AI-frame caveats

- Sample names, loads, and counts are not product copy to ship.
- Generated frames may show slightly wrong control chrome (e.g. free-text RPE). Treat layout and locked fields as the signal; implement from the Slice 3 README.

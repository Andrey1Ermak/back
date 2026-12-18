# Upper Cross

Weekly gym program + daily posture block, 100 sessions at 6 sessions a week (≈ 25 blocks of 6) (a block is 6 completed sessions, not a calendar week — skipped days just stretch the program). Same design as **Neck & Thoracic**. All weights in lb.

| Day | Main | + every day |
|---|---|---|
| 1 · Back | Wide-grip lat pulldown · one-arm lat pulldown · preacher curl | warm-up, posture block, abs, stretches |
| 2 · Posture | — | same |
| 3 · Legs | Smith shoulder press · Smith squat · cable lateral raise | same |
| 4 · Posture | — | same |
| 5 · Chest | Smith incline bench · rope pushdown · rope overhead extension | same |
| 6 · Posture | — | same |

- **Split: double progression.** Start = the weight you currently do cleanly for 3×8. Each session add a rep per set up to the top of the range
  (6–10 compound, 8–12 isolation). All sets at the top → +step (5 lb cable/DB, 10 lb Smith, 2.5 lb lateral raise) and back to the bottom. Two sets below the range → −step.
- **Posture block:** session 1 is calibration (12 clean reps, ~4 in reserve). After every session the app recalibrates from what you logged:
  e1RM of the session → next weight along a slowing growth curve. Beat the target → weight goes up sooner; miss it → weight comes down.
  Blocks 1–6: 2×12 · 7–12: 2×10 · 13–17: 2×8.
- **Abs, rotated:** posture days — crunch, hanging knee raise, plank (build up to 3 sets); split days — Pallof press, side plank (build up to 2 sets per side). Each exercise ≈ 3×/week.
  Ranges: crunch 10–15 (+5 lb, max 25), knee raise 8–12 (no weight; levels: knee raise → straight-leg raise → toes-to-bar), plank 30–45 s (+5 lb, max 45), side plank 30–45 s (+5 lb, max 25), Pallof 10–12 (+5 lb, max 60).
  Order of growth: reps/seconds in every set (+1 rep / +5 s) → all sets at the top → one more set, starting at the bottom → final set count reached and all at the top → +weight, all sets back to the bottom.
  A step comes after 2 successful sessions in a row at the same target, or right after one Easy. Hard holds; two misses in a row → one step back.
  Start of this scheme (from the last 1-set results): crunch 2×12 @ 15 lb, knee raise 2×12 strict, plank 2×35 s @ 15 lb, side plank 2×35 s @ 15 lb, Pallof 1×12 @ 35 lb.
- Sessions always go in order 1 → 6 → 1. Skipped calendar days change nothing: the next session is the next one in the rotation.
- Open on iPhone → Share → **Add to Home Screen**. Works offline.

- **Effort tap** under every progressing exercise: Easy / OK / Hard (default OK).
  Split: Easy +2 reps per set, OK +1, Hard — target holds (no weight jump either). Posture: effort adjusts the assumed reps in reserve (±2).
  Abs: any Hard in the last block holds the step, all Easy doubles it.
- **Easy acts immediately:** posture — all sets done + Easy → +1 step next session; done + OK → weight never drops below last time. Abs — done + Easy → +2 reps (+5 s; hanging knee raise +1 rep) next session instead of waiting for the block.
- **Two-strike rule:** one bad session never drops the weight — the target repeats. Two misses in a row → −step.

- **Rest is set per exercise:** squat 2:30, Smith presses and lat pulldown 2:00, arm isolation 1:15, posture row 1:15, face pull 1:00,
  one-arm / per-side work and light scapular raises 0:45–1:00, abs 0:30–1:00. Compounds get ±15 s per 2 reps below/above 8.
  After the last set: 0:45 if the next exercise hits a different muscle, otherwise the normal rest.

- **Phases** (blocks 1–6 · 7–12 · 13–17): split rep ranges 8–12 → 6–10 → 5–8 for compounds, 10–15 → 8–12 → 6–10 for isolation. At a phase change the weight is recalculated (Epley) for the new range.
- **Auto-deload:** 3+ "Hard" ratings in a block → next block has ~40% fewer sets, same weights, no target growth, no recalibration.
- Squat and incline bench: 4 sets.

- **History without extra screens:** tap a filled square in the progress grid → that session's sets; tap an exercise's name plaque → its history (first vs last, last 20 sessions).

- **Limits (no runaway sessions):** set counts never grow — split 3 sets (4 on squat/incline), posture 2 sets on posture days and 1 set on split days, abs see above
 . Reps capped by phase ranges; abs weight capped (crunch/side plank 25 lb, plank 45 lb; hanging knee raise never gets weight).
  Estimated time across all 100 sessions: posture 24–29 min, back 36–42, chest 38–43, legs 44–48.
- **Plateau reset:** same weight for 3 sessions and no rep gain → about −10% (at least one step) and rebuild from the bottom of the range.

## Sync between devices

1. Go to <https://script.google.com> → **New project**, paste `apps-script.gs`.
2. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**. Authorize.
3. Copy the web-app URL, open the app → **Sync** → paste → **Save**. Repeat on every device.

Progress is stored in `upper-cross-sync.json` in your Google Drive. If two devices disagree, the copy with more completed sessions wins; on a tie, the newer one.

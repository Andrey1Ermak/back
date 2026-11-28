# Upper Cross

Weekly gym program + daily posture block, 24 blocks of 6 sessions (a block is 6 completed sessions, not a calendar week — skipped days just stretch the program). Same design as **Neck & Thoracic**. All weights in lb.

| Day | Main | + every day |
|---|---|---|
| 1 · Back | Wide-grip lat pulldown · one-arm lat pulldown · preacher curl | warm-up, posture block, abs, stretches |
| 2 · Posture | — | same |
| 3 · Legs | Smith squat · Smith shoulder press · cable lateral raise | same |
| 4 · Posture | — | same |
| 5 · Chest | Smith incline bench · rope pushdown · rope overhead extension | same |
| 6 · Posture | — | same |

- **Split: double progression.** Start = the weight you currently do cleanly for 3×8. Each session add a rep per set up to the top of the range
  (6–10 compound, 8–12 isolation). All sets at the top → +step (5 lb cable/DB, 10 lb Smith, 2.5 lb lateral raise) and back to the bottom. Two sets below the range → −step.
- **Posture block:** session 1 is calibration (12 clean reps, ~4 in reserve). After every session the app recalibrates from what you logged:
  e1RM of the session → next weight along a slowing growth curve. Beat the target → weight goes up sooner; miss it → weight comes down.
  Blocks 1–8: 2×12 · 9–16: 2×10 · 17–24: 2×8.
- **Abs every session** (crunch, air bike, tuck crunch, hip raise, plank): +2 reps (+5 s plank) once per block if every session of the last block was completed, up to 24 reps / 60 s, then a 2nd set.
- Sessions always go in order 1 → 6 → 1. Skipped calendar days change nothing: the next session is the next one in the rotation.
- Open on iPhone → Share → **Add to Home Screen**. Works offline.

## Sync between devices

1. Go to <https://script.google.com> → **New project**, paste `apps-script.gs`.
2. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**. Authorize.
3. Copy the web-app URL, open the app → **Sync** → paste → **Save**. Repeat on every device.

Progress is stored in `upper-cross-sync.json` in your Google Drive; the newest copy wins.

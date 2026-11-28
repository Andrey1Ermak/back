# Upper Cross

Daily 24-week program for upper crossed syndrome: the same exercise pool every day, 6 sessions a week,
with sets, reps and kilograms planned and progressed automatically. Same design as **Neck & Thoracic**.

- 4 exercises: chest-supported row, landmine press, incline Y-raise, face pull + rack pec stretch and bench pullover stretch.
- Weeks 1–8: 2×12 (RPE 6) · weeks 9–16: 2×10 (RPE 7) · weeks 17–24: 2×8 (RPE 7–8). No deload weeks.
- Straight sets: 60 s rest on row and landmine, 45 s on Y and face pull. ~17–20 min (estimate shown on the Today screen).
- **Session 1 is calibration**: pick a weight for 12 clean reps with ~4 in reserve and log what you actually did.
  The app estimates e1RM (Epley with reps in reserve), projects a slowing strength curve
  (+30% row/landmine, +35% face pull, +50% Y-raise over 24 weeks) and converts it to working weights
  for each phase, rounded to real equipment steps. The full table is on the **Plan** tab.
- If a week is missed, the weight holds until you hit it. **Recalibrate** on the Plan tab rebuilds the plan from the next session.
- Every session is the full routine: warm-up (foam roller + band pass-through), 4 exercises, stretches.
- Open on iPhone → Share → **Add to Home Screen**. Works offline.

## Sync between devices

1. Go to <https://script.google.com> → **New project**, paste `apps-script.gs`.
2. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**. Authorize.
3. Copy the web-app URL, open the app → **Sync** → paste → **Save**. Repeat on every device.

Progress is stored in `upper-cross-sync.json` in your Google Drive; the newest copy wins.

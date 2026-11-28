# Upper Cross

Daily 12-week program for upper crossed syndrome: the same exercise pool every day, 6 sessions a week,
with sets, reps and kilograms planned and progressed automatically. Same design as **Neck & Thoracic**.

- 4 exercises: chest-supported row, landmine press, incline Y-raise, face pull + rack pec stretch and bench pullover stretch.
- Weeks 1–4: 2×12 (RPE 6) · weeks 5–8: 2×10 (RPE 7) · weeks 9–12: 2×8 (RPE 7–8). No deload weeks.
- Straight sets: 60 s rest on row and landmine, 45 s on Y and face pull. ~13–15 min after training, ~17 min on a rest day (estimate shown on the Today screen).
- Weight goes up one step a week if every set of the previous week was completed; otherwise it stays.
- Enter your real weights in the first session — progression continues from what you log.
- **Rest day** button adds the warm-up (foam roller + band pass-through); after a main gym session it is skipped.
- Open on iPhone → Share → **Add to Home Screen**. Works offline.

## Sync between devices

1. Go to <https://script.google.com> → **New project**, paste `apps-script.gs`.
2. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**. Authorize.
3. Copy the web-app URL, open the app → **Sync** → paste → **Save**. Repeat on every device.

Progress is stored in `upper-cross-sync.json` in your Google Drive; the newest copy wins.

# Upper Cross

Daily 12-week program for upper crossed syndrome: the same exercise pool every day, 6 sessions a week,
with sets, reps and kilograms planned and progressed automatically. Same design as **Neck & Thoracic**.

- Weeks 1–3: 2×12 (RPE 6) · week 4: deload 1×12 · weeks 5–7: 3×10 (RPE 7) · week 8: deload · weeks 9–11: 3×8 (RPE 7–8) · week 12: deload.
- Pairs are supersets (row + landmine, Y + T): 15 s to switch, 60 s rest. Every session fits in ≤ 30 min; the estimate is shown on the Today screen.
- Weight goes up one step a week if every set of the previous week was completed; otherwise it stays.
- Enter your real weights in the first session — progression continues from what you log.
- **E3 day** button (neck work stays in E3): stretches only, on days you do the E3 program.
- Open on iPhone → Share → **Add to Home Screen**. Works offline.

## Sync between devices

1. Go to <https://script.google.com> → **New project**, paste `apps-script.gs`.
2. **Deploy → New deployment → Web app**: *Execute as* **Me**, *Who has access* **Anyone**. Authorize.
3. Copy the web-app URL, open the app → **Sync** → paste → **Save**. Repeat on every device.

Progress is stored in `upper-cross-sync.json` in your Google Drive; the newest copy wins.

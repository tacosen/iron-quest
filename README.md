# Iron Quest

A gamified weightlifting tracker in a single HTML file. No accounts, no server, no build step.

## Features
- **XP & levels**: +10 per session, +1 per set (combo up to 2x), +10 per PR, +25 per achievement, +50 per skill, +100 per boss. Level up every 700 XP (roughly every 6 weeks).
- **PR detection**: tracks estimated 1RM per exercise (Epley formula); bodyweight moves track reps.
- **Weekly streak**: one automatic freeze per month covers a single missed week.
- **Full-week streak bonus**: log Tuesday, Thursday, Friday and Saturday in one week for a treat under $10; every 4th full week in a row earns a bigger prize that grows with the streak.
- **Loot drop**: draw a random free treat after every session.
- **Daily workouts**: a repeating plan for Tuesday, Thursday, Friday and Saturday.
- **Boss fights**: set a target lift and deadline; beat it in a logged set.
- **Skill tree**: custom skills to unlock.
- **Fight-round timer**: boxing-style work/rest rounds with beeps and vibration.
- **Backup**: one tap saves your progress as a JSON file, with a weekly reminder; Import restores it. Data lives in your browser's localStorage.

## Run it from anywhere (GitHub Pages)
1. Create a new public repo on GitHub, e.g. `iron-quest`.
2. Upload `index.html` (and this README) with **Add file → Upload files**, then commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or so it's live at `https://<your-username>.github.io/iron-quest/`.
5. On your phone, open that link and use **Share → Add to Home Screen** so it works like an app.

## Notes
- Data is per device and per browser. Use Back up now and Import to move it.
- Clearing Safari website data will erase it, so back up regularly.

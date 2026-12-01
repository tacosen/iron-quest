# Iron Quest

A gamified weightlifting tracker in a single HTML file. No accounts, no server, no build step.

## Features
- **XP & levels**: +10 per lifting session, +1 per set (combo up to 2x), +10 per PR, +25 per achievement, +50 per skill, +100 per boss. Level 2 at 450 XP (about 2 weeks), level 3 at 950, then every 1,200 XP (roughly every 5–6 weeks).
- **PR detection**: tracks estimated 1RM per exercise (Epley formula); bodyweight moves track reps.
- **Weekly streak**: one automatic freeze per month covers a single missed week.
- **Full-week streak bonus**: log Tuesday, Thursday, Friday and Saturday in one week for a treat under $10 and a +15 XP Full Week Lock-In, opened from a treasure chest; every 4th full week in a row earns a bigger prize that grows with the streak.
- **Streak Armor**: earn one every 4 full weeks in a row (hold 1 at a time). Spend it on a missed week to keep the streak; that week earns no treat.
- **Perfect Week**: log every day Monday to Saturday, boxing included, for +25 XP.
- **Loot drop**: draw a random free treat after every session. Some cards are perks instead: XP Surge (+15 XP next session), Extended Grace (+60s combo window next lift) and the rare Streak Shield (1 Streak Armor, or +50 XP if you already hold one).
- **Guided workouts**: start a Tuesday or Thursday lift and it walks you through each superset (A1, A2, A3, then rest, then repeat), filling in your weight and reps.
- **Weekly plan**: boxing class check-ins on Monday and Wednesday (+25 XP), lifting on Tuesday and Thursday, conditioning intervals on Friday that log each round with a combo (about 30 XP), weight management on Saturday (+10 XP), and optional Sunday sparring (+15 XP).
- **Boss fights**: set a target lift and deadline; beat it in a logged set. A starter boss is added if none is open.
- **Skill tree**: bodyweight, dumbbell, band and pull-up bar skills to unlock; edit any of them.
- **Fight-round timer**: boxing-style work/rest rounds with beeps and vibration.
- **Backup**: one tap saves your progress as a JSON file, with a weekly reminder; Import restores it. Optionally it saves to a Google Drive folder you choose each time you finish a workout (setup below). Data lives in your browser's localStorage.

## Run it from anywhere (GitHub Pages)
1. Create a new public repo on GitHub, e.g. `iron-quest`.
2. Upload `index.html` (and this README) with **Add file → Upload files**, then commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or so it's live at `https://<your-username>.github.io/iron-quest/`.
5. On your phone, open that link and use **Share → Add to Home Screen** so it works like an app.

## Google Drive backup (optional, one-time setup)
The app only talks to Google after you fill in the three values below. It saves one file, `iron-quest-backup.json`, to a folder you pick; Drive keeps earlier versions of it.
1. In the [Google Cloud console](https://console.cloud.google.com), create a project.
2. **APIs & Services → Library**: enable **Google Drive API** and **Google Picker API**.
3. **OAuth consent screen**: choose External, then add your own Google account as a test user.
4. **Credentials → Create credentials → OAuth client ID → Web application**. Under Authorized JavaScript origins add `https://<your-username>.github.io`. Copy the **Client ID**.
5. **Credentials → Create credentials → API key**. Restrict it to HTTP referrers `https://<your-username>.github.io/*` and to the Picker API. Copy the **API key**.
6. Copy the **Project number** from the project's dashboard or settings.
7. Paste the three values into `GOOGLE` near the top of the Drive section in `index.html`. They are public identifiers, not passwords.
8. In the app, open **History → Connect Google Drive** and pick your folder.

Google's short-lived tokens mean the backup runs from your **Finish** tap and may briefly open a Google sign-in window. If it's skipped, tap **Back up now**.

## Notes
- Data is per device and per browser. Use Back up now and Import to move it.
- Clearing Safari website data will erase it, so back up regularly.

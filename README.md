# Iron Quest

A gamified weightlifting tracker in a single HTML file. No accounts, no server, no build step.

## Features
- **XP & levels**: +10 per lifting session, +1 per set, +10 per PR, +25 per achievement, +50 per skill, +100 per boss. Level 2 at 450 XP (about 2 weeks), level 3 at 950, then every 1,200 XP (roughly every 5–6 weeks).
- **PR detection**: tracks estimated 1RM per exercise (Epley formula); bodyweight moves track reps.
- **Weekly streak**: one automatic freeze per month covers a single missed week.
- **Full-week streak bonus**: log Tuesday, Thursday, Friday and Saturday in one week for a treat under $10 and a +15 XP Full Week Lock-In, opened from a treasure chest; each full week climbs the prize ladder, and every 4th step earns a bigger prize that grows as you climb. A missed week drops you back to the last prize you reached, not to zero; each further missed week in a row drops one more prize.
- **Streak Armor**: earn one at every 4th step of the ladder (hold 1 at a time). Spend it on a missed week to keep your progress toward the next prize; that week earns no treat.
- **Perfect Week**: log every day Monday to Saturday, boxing included, for +25 XP.
- **Loot drop**: draw a random free treat after every session. Some cards are perks instead: XP Surge (+15 XP next session), Extended Grace (+60s to start your next set on pace, next lift) and the rare Armor Drop (1 Streak Armor, or +50 XP if you already hold one). What you drew is saved with the session in History.
- **Guided workouts**: start a Tuesday, Thursday or Saturday lift, or Friday's stretch & yoga flow, and it walks you through each superset (A1, A2, A3, then rest, then repeat), filling in your weight and reps.
- **Make-ups**: missed a workout earlier this week, or busy on a workout day later this week? Do it on another day and it counts for the day it was planned, so your full week and Perfect Week still add up. Look for **Missed earlier this week** on the Train card, or pick that day in the weekly plan. Make-ups stay within the current week (Monday to Sunday). Boxing class check-ins can only be logged on or after their day.
- **Weekly plan**: boxing class check-ins on Monday and Wednesday (+25 XP), lifting on Tuesday, Thursday and Saturday (each opens with a jump block for bone density), a guided stretch & yoga flow on Friday, and optional Sunday sparring (+15 XP).
- **Boss fights**: set a target lift and deadline; beat it in a logged set. A starter boss is added if none is open.
- **Skill tree**: bodyweight, dumbbell, band and pull-up bar skills to unlock; edit any of them.
- **Fight-round timer**: boxing-style work/rest rounds with beeps (and vibration on Android; iPhone browsers don't support it).
- **Rest and combo**: rest is 90 s by default and at least 150 s after a heavy bone-loading block. Start the next set when rest ends (or within 5 s before) to climb the combo (shown as ●●○, up to three; three is On fire). Starting earlier keeps your combo but doesn't raise it. Combo is a pacing cue only and doesn't change XP. The screen stays on while a workout is open.
- **Progression**: when you hit every target rep at one weight last time, the next session nudges you up and says so. The four heavy lifts (goblet squat, DB sumo deadlift, DB Romanian deadlift, Bulgarian split squat) go up one step (5 lb or 2 kg). Other weighted moves add reps first, 2 at a time up to 4 over the target (8 → 10 → 12), then go up one step and back to the target.
- **Left a workout open?** After 6 hours untouched, the tabs come back and Train asks you to finish it (keeping its sets) or discard it. Logging another set carries on as normal.
- **Backup**: one tap saves your progress as a JSON file, with a weekly reminder; Import shows what a backup holds and asks before replacing anything, and History can undo the last import. Optionally it saves to a Google Drive folder each time you finish a workout (setup below). Data lives in your browser's localStorage.

## Run it from anywhere (GitHub Pages)
1. Create a repo on GitHub, e.g. `iron-quest`. GitHub Pages on a free plan needs it to be public, and a public repo shows its whole history and your reward lists, so keep secrets out of it.
2. Upload `index.html` (and this README) with **Add file → Upload files**, then commit.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or so it's live at `https://<your-username>.github.io/iron-quest/`.
5. On your phone, open that link and use **Share → Add to Home Screen** so it works like an app.

## Google Drive backup (optional, one-time setup)
The page loads its fonts from Google Fonts every time it opens, and loads Google's sign-in script when you open History. Your progress only goes to Google after you tap **Connect Google Drive**. It makes a folder called "Iron Quest backups (app)" in your My Drive and saves one file there, `iron-quest-backup.json`. Drive keeps earlier versions of it. The app can only see files it made itself.
1. In the [Google Cloud console](https://console.cloud.google.com), create a project and enable the **Google Drive API**.
2. **Google Auth platform**: set up an External app and add your own Google account as a test user.
3. **Clients → Create client → Web application**. Under Authorized JavaScript origins add `https://<your-username>.github.io`. Copy the **Client ID**.
4. Paste the Client ID into `GOOGLE` in the Drive section of `index.html`. It is a public identifier, not a password.
5. In the app, open **History → Connect Google Drive** and allow access.

Google's short-lived tokens mean the backup runs from your **Finish** tap and may briefly open a Google sign-in window. If it's skipped, tap **Back up now**.

## Notes
- Data is per device and per browser. Use Back up now and Import to move it.
- Clearing Safari website data will erase it, so back up regularly.

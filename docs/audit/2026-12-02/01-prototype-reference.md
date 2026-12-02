# Prototype (`iron-quest`) as the behaviour reference

Scope: `iron-quest/index.html` (1,668 lines, 126,254 bytes) and `README.md`, commit `e1f596c7dc18640d3f87ee856361507e275125fa`, read in full. All line numbers are `index.html` unless stated.

What I ran (all in my scratch folder, outside the clones; Playwright headless Chromium, all `http(s)` requests aborted so nothing left the machine, no screenshots, nothing clicked that reaches Google):
- `git shortlog`, `git log --stat`, `git log -S/-G` for secrets and the client ID (commands shown in findings).
- Probe scripts `a1/probe/p1.js` to `p8.js`: corrupt/missing storage seeds, import of odd files through the real file input, HTML-injection probes with a harmless marker (`window.__probe`), blocked-storage simulation, game-rule functions called directly in the page (levels, PR, streak, armor, 200,000 loot draws), request logging, timer behaviour with a controlled clock.
- Not done: nothing run on a real iPhone (iOS lock-screen behaviour is INFERRED from code plus the headless timer test); Google OAuth never exercised (read only).

## Summary

The prototype is a complete, readable statement of the game, and the rules below are precise enough to compare line by line with the new app's rules module. As a product the owner uses today it has two real data-loss traps. First, "Import" accepts any valid JSON file (even `{}` or another app's file), says "Backup restored", and erases all current progress. Second, if the saved value is damaged the page silently starts fresh and saves over it; and some wrong-typed values (an `xp` that is text, `sessions` that is not a list) either freeze the tab or leave a blank page that only "clear website data" can fix. A crafted backup file can also run script in the page (proved), and the script persists, so it reruns every time the app opens; because both apps share the `tacosen.github.io` origin it could read the other app's storage. A real Google API key was committed on 2026-12-01 and removed the same day, but it is still in history. The README's claim that the page only talks to Google after Connect is false (fonts load immediately, Google's sign-in script loads when History is opened). The new app must not copy the import, load and timer behaviours; it should copy the rules.

## Findings

### PROTO-1: Import overwrites progress with anything that parses as JSON
- Severity: High
- Blocks a commercial release: no (prototype never sold); the new app must not copy this
- Status: VERIFIED
- Evidence: line 1640: `S = { ...DEFAULTS(), ...JSON.parse(txt), drive: S.drive }; ... save(); render(); toast('Backup restored')`. The only guard is the `.catch` on a JSON syntax error (1641). Probe `p3.js`, state seeded with xp 1234 and one session, then Import through the real file input:
  - `{}` -> toast "Backup restored", stored xp 0, sessions 0
  - `[]`, `"x"`, `null`, `{"hello":"world"}` (another app's file) -> same: "Backup restored", xp 0
  - `hello` (not JSON) -> "That file didn't look like a backup", xp 1234 kept.
- Why it matters: picking the wrong file in the Files picker, or a file from the other app, silently erases all progress. There is no "are you sure", no preview, and the old state is not kept.
- Recommendation: In the new app, validate a backup against a versioned schema before touching current data, show what it contains (sessions, level, date) and ask to confirm, and keep the previous data until the import succeeds.

### PROTO-2: Damaged stored values either vanish silently or brick the page
- Severity: High
- Blocks a commercial release: no (prototype); lesson for the new app
- Status: VERIFIED
- Evidence: load path 464-471 wraps `JSON.parse` in `try/catch {}` and returns defaults on any failure. Startup then runs `seedStarters()` (1646-1655, called 1655) which ends in `save()` because `starterSeeded` is false in the defaults. Probe `p1.js`:
  - seed `{bad json` -> stored value afterwards is a fresh default state (seed gone), no error, no message.
  - seed truncated mid-JSON, `null`, `5` -> same. `[1,2]` -> stored `{"0":1,"1":2,"xp":0,...}`.
  - `{"xp":900,"sessions":"oops"}`, `sessions:null`, `bosses:{}` -> `pageerror: S.sessions.flatMap is not a function` and `#main` is empty (blank page); the bad value stays in storage so every reload is blank, and Reset is unreachable.
  - `{"xp":"abc"}` and `{"xp":1e400}` (parses to Infinity) -> the tab never finishes loading (`page.reload` timed out at 6 s, repeated in `p2.js`). Cause: `levelInfo` (485-492) is `for(;;)` and `xp < floor + cost` is never true for NaN/Infinity. `xp:-5` and `xp:null` load fine.
  - Import of `{"sessions":5}` saves first, then renders and crashes: toast says "didn't look like a backup" but storage already holds the broken state (xp 0, `sessions: 5`) and a reload gives a blank page. Import of `{"xp":"abc"}` hangs the page.
- Why it matters: one bad write (or one bad import) can lose all progress without any message, or leave the app unusable until site data is cleared, which also erases the progress. Nothing keeps the unreadable raw value.
- Recommendation: New app: on a failed or invalid read, keep the raw value aside and tell the user; never write the default state over an unreadable one; validate types on load; make level maths terminate on any input.

### PROTO-3: A crafted backup file runs script in the page, and keeps running
- Severity: Medium (needs the owner to import a hostile file; impact is high because storage is shared across both apps)
- Blocks a commercial release: no (prototype); the new app's import and rendering must be safe
- Status: VERIFIED
- Evidence: the page escapes names (`esc`, line 372) but not numbers, dates, units, tags or ids that arrive from the save/import. Imported `S` is not type-checked (1640). Probe `p4.js` put `<img src=x onerror=window.__probe=1>` into one field at a time and visited all four tabs:
  - `unit` -> script ran (History tab; unit printed raw at e.g. lines 967, 1022, 1361, 1369, 1372)
  - `sessions[].tags` -> ran (History, 1360 `(x.tags||[]).join(' · ')` raw)
  - `sessions[].xp` -> ran (1358 `+${x.xp} XP`)
  - `bosses[].r` -> ran (Train, 1158 `${b.r} reps`)
  - `bonuses[].week` (inside an attribute, 1192 `data-week="${b.week}"`) -> ran
  - Not exploitable (escaped or numeric-coerced): exercise names, skill names, reward lists (forced back to the in-file lists at 1640), `current.sets[].w`, `restSec`.
  End to end through the real UI (`p5.js`): Import of `{"unit":"<img src=x onerror=\"window.__probe=localStorage.getItem('otherapp.secret')\">"}` set `__probe` to the value of a localStorage key I had planted, immediately after import, and again after a reload (the payload is saved, 1640, and reloaded unvalidated, 468). No CSP exists (grep for `Content-Security` returns nothing).
  Other `innerHTML` sinks (754, 756, 800, 1260, 1436, 1556, 1661) all use `esc()` on text or built-in constants; `eval`, `new Function`, `document.write`, `insertAdjacentHTML`: none (grep).
- Why it matters: localStorage is per origin, not per path, so on `tacosen.github.io` injected script in the prototype can read and rewrite every other app on that origin, including `iron-quest-app`'s data, and can use the in-memory Drive token (`gToken`, 845). The attacker still has to get the owner to import their file.
- Recommendation: In the new app, validate and type-check imports before use and never build markup from stored values (use text-only rendering). Serve the new app from its own origin, not a shared one; add a strict content security policy.

### PROTO-4: A real Google API key was committed, then removed, and is still in history
- Severity: Medium
- Blocks a commercial release: no for the prototype; yes for the new app's history hygiene (do not carry this history across)
- Status: VERIFIED
- Evidence: `git log --all -G'AIza...' ` lists commits `6097288` (added, "Add optional Google Drive backup", 2026-12-01) and `61a036b` (removed, "Save Drive backups to an app-made folder instead of the picker", 2026-12-01). The removed line was `const GOOGLE = { clientId: '33738256…', apiKey: 'AIzaSyBq…', appId: '33738256…' }` (first 8 characters shown only). It existed for the Google file picker, which was dropped in `61a036b`. HEAD has no `apiKey`. The repo is private (`gh repo view`: `"isPrivate":true`). No `GOCSPX`/client_secret string appears in any commit (the `-G` hits on `Bearer` are only the normal Authorization header, 866, 873, 881).
- The OAuth client ID is still in HEAD at line 838 (first 8 characters `33738256`). That is designed to be public (README says so) and is not a secret, but it ties the page to her Google Cloud project.
- Why it matters: a Google API key in history can be used by anyone who sees the repo to spend that project's quota. Risk is low while the repo is private, higher if it is ever made public (the README's setup steps tell her to make it public).
- Recommendation: In Google Cloud Console delete the key (it is unused since `61a036b`) or restrict it; do not make this repo public with history intact.

### PROTO-5: README says the page only contacts Google after Connect; it contacts Google immediately
- Severity: Medium
- Blocks a commercial release: no (prototype); matters for the new app's privacy policy
- Status: VERIFIED
- Evidence: README line "The app only talks to Google after you tap **Connect Google Drive**". Probe `p6.js` (requests logged, then aborted): on page load, `stylesheet https://fonts.googleapis.com/css2?family=Archivo+Black&family=Barlow+Condensed…` (line 14; also `preconnect` 12-13); after opening the History tab with Drive never connected, `script https://accounts.google.com/gsi/client` (line 761, `driveReady() && (S.drive || tab === 'history')`, loader 847, URL 840). Neither carries an integrity hash (grep `integrity` finds nothing); Google's sign-in script cannot be pinned by hash because Google changes it, so it is a trust-in-Google dependency by design. YouTube links (1000, 1034) only contact YouTube when tapped (`target=_blank rel=noopener`). No analytics, no images or other scripts. No other `fetch` than the Drive ones.
- Why it matters: fonts from Google's servers disclose the visitor's IP address to Google on every open; this is the kind of thing European privacy reviews flag (INFERRED, not tested in law). For the prototype only the README is wrong.
- Recommendation: New app: bundle the fonts locally and make no third-party request before sign-in; state the real contact list in the privacy policy.

### PROTO-6: Timers do not catch up after the phone locks, and nothing keeps the screen or audio alive
- Severity: Medium
- Blocks a commercial release: no for the prototype; yes for the new app's workout timers (core use)
- Status: VERIFIED for the logic (controlled clock, `p8.js`); iOS behaviour INFERRED
- Evidence: timers use `setInterval(…, 200)` (1110, 1232) and compute from an end timestamp, which survives throttling. But each tick advances only one phase and restarts the next phase from `Date.now()` (`cRun`, 1107; 1237-1238). Probe: Friday conditioning started (20 s work, 10 s rest), clock jumped 300 s, one tick -> `phase: rest, done: 1, left: 10, xp: 1`: one round banked, the other four-plus minutes of rounds are lost, and the rest starts fresh. Fight-round timer: clock jumped 1,000 s -> `phase: rest, round: 1, left: 60`. Searches: `grep -n -i 'wakeLock\|visibilitychange\|pagehide'` -> no matches, so no wake lock and no catch-up on return; `grep -n 'resume()'` finds only `cResume` (1126), so the audio context (1205-1213, created lazily, never resumed) may stay silent after an iOS interruption (INFERRED). The rest bell fires only when `st.left === 0` exactly at a 500 ms poll (1271); after a lock `left` is already negative so no bell. Vibration: `navigator.vibrate` (1214) is not supported on iPhone Safari (INFERRED from the platform).
- Why it matters: a user who locks the phone mid-round gets wrong round counts and XP, no sound, and no vibration. For a workout timer that is the main failure mode.
- Recommendation: New app: schedule the end of each phase as a local notification, compute all elapsed phases on return, keep the screen awake during a workout, and resume audio explicitly.

### PROTO-7: Changing units does not convert stored numbers
- Severity: Medium
- Blocks a commercial release: no (prototype); a rule the new app must decide
- Status: VERIFIED (code)
- Evidence: line 1635 `if (el.id === 'unitSel') { S.unit = el.value; save(); }` only changes the label. Stored weights (`sets[].w`, `prs`, `bosses[].w`) are unchanged; the Heavy Day achievement threshold switches from 4000 to 2000 (606), step size 5 to 2 (958), barbell visual scale 100 to 45 (786).
- Why it matters: a lifter who switches lb to kg sees every old 100 lb set read as 100 kg, and PRs and boss targets are wrong.
- Recommendation: Store weights in one fixed unit and convert only for display.

### PROTO-8: Date and clock handling: sound across daylight-saving time, weak against a changed clock
- Severity: Low
- Blocks a commercial release: no
- Status: VERIFIED (`p6.js`, `p8.js`) except the midnight case (code only)
- Evidence: all dates are local `YYYY-MM-DD` strings (377-383); weeks start Monday (`weekKey` 381). Day arithmetic uses `setDate` so it survives daylight saving: in `America/New_York`, `addDays('2026-03-07',1)`=`2026-03-08`, `+2`=`2026-03-09`, `addDays('2026-10-31',1)`=`2026-11-01`, `addDays('2026-11-01',1)`=`2026-11-02`; Sundays map to the Monday six days earlier (`2026-11-29 -> 2026-11-23`, `2026-12-06 -> 2026-11-30`). Backup age uses `Math.round(diff/864e5)` (807, 1154) which is safe. Weak points: (a) combo/rest use `Date.now()` and a stored `lastAt` (532): setting the clock back one hour left `left: 3690, alive: true, step: 2`, so the combo stays alive for an hour; (b) a session's date is fixed when it starts (1517 `date: todayISO()`), so one started before midnight and finished after is dated the earlier day (INFERRED from code); (c) travelling across time zones changes which week "today" is, since dates carry no zone; (d) nothing stops sessions being logged with a changed device clock.
- Why it matters: streaks and treats are the product's reward loop; they can be gamed or shifted by clock changes, but nothing is lost.
- Recommendation: Decide the rule for the new app (server time versus device time) and write it down; ignore stored timestamps in the future.

### PROTO-9: Drive backup: narrow scope, token in memory only, failures mostly quiet
- Severity: Low
- Blocks a commercial release: no
- Status: VERIFIED (code only; Google not contacted)
- Evidence: flow is the Google Identity Services token client (`initTokenClient`, 857) with scope `https://www.googleapis.com/auth/drive.file` only (839), so the app can only see files it created. `requestAccessToken({prompt: ''})` (861). The access token is kept in a page variable `gToken` (845, 859) with `gTokenUntil = now + (expires_in - 60) s`; never written to storage; on 401 it is cleared (899). No refresh token (token flow). Uploaded: the whole saved state minus the `drive` link (816), as `iron-quest-backup.json` in folder `Iron Quest backups (app)` (841-842), via multipart PATCH or POST (877-889). `S.drive` (folderId, folderName, fileId, lastOk) is stored in localStorage. Errors: `driveBackup` (890-903) shows a toast ("Drive backup skipped. Tap Back up now" when run from Finish; a specific message otherwise); toast lasts 2.4 s (741). `S.lastBackup` and `S.drive.lastOk` update only on success, so the History card and the weekly "Back up your progress" card (810-815, 7-day threshold 804) show the staleness later. Gaps: no timeout, so a sign-in window that never reports back leaves the promise pending (INFERRED); Disconnect (1600) clears the token variable but does not revoke it at Google; the backup JSON includes the whole reward lists (see data format) and the in-progress session.
- Why it matters: the design is sound for a personal app; the worst case is a missed backup that the weekly card catches.
- Recommendation: Not applicable to the new app unless Drive stays a feature; if so, keep `drive.file` scope and revoke on disconnect.

### PROTO-10: README and code disagree in several places
- Severity: Low
- Blocks a commercial release: no
- Status: VERIFIED
- Evidence:
  - README "A starter boss is added if none is open." Code (1646-1654) seeds a boss once ever, guarded by `starterSeeded` (default false, set true at 1653), and also seeds three starter skills only if all skills are done.
  - README "Weekly streak: one automatic freeze per month..." The weekly streak function `streak()` (512) is used only by two achievements (604-605, `grep -n 'streak('` shows only these); the visible streak everywhere is the Full-Week streak (544-545).
  - README "Loot drop: ... Some cards are perks". In-app text (1324): "Common 70%, Uncommon 25%, Rare 5%" is the tier chance only; with perks included the measured odds (200,000 draws, `p6.js`) are: common treat 70.06%, uncommon treat 12.54%, rare treat 3.32%, XP Surge 6.15%, Extended Grace 6.29%, Streak Shield 1.64%.
  - README "backup... with a weekly reminder": the reminder is an in-app card on Train (810), not a notification, and appears only when no session is open.
  - In code but not README: alternative workouts (Cardio / Strength) and their XP (628-631, 1057-1064), Swap this exercise (ALTS 680-697, 1553-1568), +30s rest and rest length (1547-1552, 1259-1265), kg/lb (1334), copy-session-summary (1541-1545), achievements list (597-611), volume chart (1339-1353), personal-records list (1367-1370), rewards for each level (1388), kg/lb and per-side ("each") volume (497), edit/delete of skills and bosses (1590, 1531-1533), Reset (1602), the "New level curve" popup (1657-1665).
  - In README but not in code: nothing found missing.
- Why it matters: the README is not a safe specification; the code is.
- Recommendation: Use this report (not the README) as the rule reference.

### PROTO-11: Combo multiplier barely changes XP because of rounding
- Severity: Low
- Blocks a commercial release: no
- Status: VERIFIED (`p6.js`)
- Evidence: `setXP = Math.round(XP.set * combo)` (498) with `COMBO = [1, 1.2, 1.5, 2]` (368) gives 1, 1, 2, 2 XP per set; the 1.2x step earns nothing extra. README: "combo up to 2x".
- Why it matters: if the new app computes XP with unrounded values or different rounding, XP totals will drift from the prototype.
- Recommendation: Decide the rounding rule explicitly and test it (row R-3 below).

### PROTO-12: Boss bar can read "complete" before the boss is beaten
- Severity: Low
- Blocks a commercial release: no
- Status: VERIFIED (code)
- Evidence: `bossCard` progress (1150-1153) uses the best weight over all history including sets logged before the boss was created (`allSets()` 714, `bestAt` 715); the win is only recorded at Finish for sets in that session (1404). So the card can show COMPLETE with the boss still open, and a past set never wins it.
- Why it matters: confusing, no data lost.
- Recommendation: Define whether history before creation counts.

### PROTO-13: No version number in the saved data; migrations are ad hoc
- Severity: Low
- Blocks a commercial release: no for the prototype; yes for the new app (needs a versioned format)
- Status: VERIFIED
- Evidence: key is `ironquest.v1` (356) and has never changed (`git log -p` shows `const KEY = 'ironquest.v1'` from the first commit `364ac63`) although fields were added in at least five commits (`bonuses` 607a7de, `lastBackup/armor/perks/perfectWeeks/starterSeeded` 1ab16cf, `skillsV` b9d41e0, `levelSeen` 1ab16cf, `drive` 6097288). Old saves are handled by spreading the defaults under the saved object (468) plus two special cases: `migrateSkills` (473-478, runs when `skillsV < 2`) and `levelSeen` derived from the old 700-XP curve (481). Fields removed along the way (`diceRolls`, `spinTokens`) are left in old saves and exported (nothing deletes them).
- Why it matters: the next change to the format can only be handled by guessing from field presence.
- Recommendation: New app: explicit schema version and numbered migrations from day one.

### PROTO-14: Two tabs or devices overwrite each other
- Severity: Low
- Blocks a commercial release: no
- Status: INFERRED (code read)
- Evidence: the whole state `S` lives in memory and is written whole on every change (482); `grep -n "addEventListener('storage'"` finds nothing; no `visibilitychange` handler. A stale tab saving later replaces newer data.
- Why it matters: a second open tab (or the home-screen app plus Safari) can silently roll back progress.
- Recommendation: New app: single source of truth with timestamps or server sync rules.

### PROTO-15: XP and loot can be farmed
- Severity: Info
- Blocks a commercial release: no
- Status: VERIFIED (code)
- Evidence: any number of sessions per day: after a day is logged the card offers "Start another session" (940); each Finish gives +10 session XP, +1/set, a loot draw (1395-1415) and counts a session towards achievements. Skill toggle is reversible (+50/-50, 1593) and deleting a done skill takes 50 back (1590). Level-ups are never revoked.
- Why it matters: only matters if the new app shares progress or compares users.
- Recommendation: Decide per rule whether it is by design.

### PROTO-16: Blocked or full storage: handled gracefully, but only with a brief toast
- Severity: Info (this is a good-behaviour finding)
- Blocks a commercial release: no
- Status: VERIFIED
- Evidence: `p6.js`: with `getItem` throwing SecurityError and `setItem` throwing QuotaExceededError, and separately with the `localStorage` getter itself throwing: no page error, page renders; toast "Couldn't save — storage blocked" (482). Progress then exists only in memory until the tab closes; the toast lasts 2.4 s and there is no persistent warning.
- Why it matters: private mode users lose everything on close without a clear warning.
- Recommendation: New app: show a persistent banner when saving fails.

### PROTO-17: Personal content is hard-coded (what the new app had to remove)
- Severity: Info
- Blocks a commercial release: no (already removed in `iron-quest-app`, checked by another auditor)
- Status: VERIFIED
- Evidence (by line, general terms only): owner's treat and prize lists with named shops, brands and local venues 398-422; level-up experiences tied to a home city and local sports and venues 424-435; free loot lists referencing a pet and home-area walks, hobbies and studio activities 436-460; owner's boxing-class and solo-lift weekly routine with form-video links 622-657 (Tuesday and Thursday lifts 636-657, check-in days 627-633); alternative-exercise swaps 680-697 (equipment-neutral, not personal); starter boss and skills 387-391 and 1646-1654; README (personal setup text, "ask Claude" at line 1333). A real OAuth client ID and Google project number 838; history held a real API key (PROTO-4); commit emails are GitHub noreply addresses (no real email found in `git shortlog -sne`).
- Why it matters: any of this left in the new app would be personal data in a commercial product.
- Recommendation: Use this list as the checklist when comparing with the app's `index.html`.

### PROTO-18: Single-file structure
- Severity: Info
- Status: noted only (out of scope by the owners' decision).

## Feature inventory

| # | Feature | What it does | Where (function: line) | In README? |
|---|---|---|---|---|
| F1 | Header: XP bar, level, combo pill | Shows level progress and current combo multiplier | `renderHeader` 764, `renderRest` 1245, markup 331-337 | yes |
| F2 | Four tabs | Train, Quests, Rewards, History | nav 341-346, `render` 751, handler 1507 | partly |
| F3 | Train: session card | "Ready, player one?"; start workout; shows "Workout complete" once today is logged | `sessionModule` 930, `viewTrain` 921 | yes |
| F4 | Guided workout | One move at a time in superset order (A1,A2,A3, rest, repeat); weight and reps prefilled; Undo, Skip, Swap, Other | `stepsFor` 663, `guideCard` 986, `logSet` 1476, `nextUndone` 700, handlers 1569-1580 | yes |
| F5 | Free-form logging | Exercise (with suggestions), weight, reps steppers, dumbbell picture; Log set | `sessionModule` 957-980, `adj` handler 1534, `dbSVG` 783 | partly |
| F6 | Swap exercise | Per-session swap from a list of equipment alternatives; shows "Swapped from" | `ALTS` 680-697, handlers 1553-1568, `swapped` 698 | no |
| F7 | Weekly plan card | Day chips, today's routine, move rows with video links; jump to a move | `planCard` 1134, `planBody` 1027, `pickMove` 1143 | yes |
| F8 | Check-ins (boxing, weight management, sparring) | One tap logs the day with XP and optional tags | `CHECKINS` 627-633, `checkinActions` 1051, `checkIn` 1074 | yes |
| F9 | Alternative workouts | Cardio or Strength fallback for check-in days at reduced XP | `ALT_PRESETS` 658, `altCheckIn` 1061, handler 1523 | no |
| F10 | Friday conditioning | Interval timer (12 rounds of 20 s on, 10 s off) with combo XP per round, pause and finish | `C` 1081, `cStart` 1108, `cTick` 1112, `cFinish` 1127, `condBody` 1085 | yes |
| F11 | Fight-round timer | Work/rest rounds (1-5 min, 30-120 s), beeps, vibration | `T` 1203, `timerCard` 1215, `tStart` 1232, `tTick` 1234 | yes |
| F12 | Rest bar and combo | Rest countdown, grace window, +30 s, rest length (60/90/120/180 s), combo bump; bell at 0 | `comboState` 529, `renderRest` 1245, interval 1268, `rest30` 1547 | partly |
| F13 | Sounds and vibration | WebAudio square beeps and `navigator.vibrate` | `beep` 1205, `buzz` 1214 | yes |
| F14 | XP, levels, level-up rewards | XP bar, level popup, reward per level | `levelInfo` 485, `levelUps` 1386, `viewRewards` 1313 | yes |
| F15 | PR detection | Estimated 1RM, bodyweight reps; PR badges and +10 XP | `e1rm` 494, `sessionPRs` 500, `finish` 1397 | yes |
| F16 | Finish modal | XP total, boss, achievements, level-ups, perfect week, chest, loot card, copy summary | `finish` 1395-1451 | partly |
| F17 | Loot drops and perks | Weighted tier then card; perks XP Surge, Extended Grace, Streak Shield | `drawLoot` 1463, `PERKS` 1457, `perkStrip` 914 | yes |
| F18 | Full-week bonus and chest | All four solo days in a week: +15 XP, treat chest, big prize every 4th | `awardBonus` 546, `chestHTML` 587, `bonusHTML` 592, claim 1583 | yes |
| F19 | Streak Armor | Earn every 4 full weeks (hold 1); spend to protect a missed week | `armorOffer` 563, `armorStatus` 572, handlers 1529-1530 | yes |
| F20 | Perfect Week | Log Mon-Sat: +25 XP | `awardPerfect` 556 | yes |
| F21 | Daily bounties | Today's moves ticked off, week ticks, Perfect Week bar | `bountiesSide` 1177 | partly |
| F22 | Boss fights | Target lift with optional deadline, +100 XP, edit/delete, starter boss | `bossCard` 1150, form 1292-1299, submit 1619, win 1401-1405 | yes |
| F23 | Skill tree | Check off skills for +50 XP, add/edit/delete | `viewQuests` 1276, handlers 1590-1596, 1624-1630 | yes |
| F24 | Achievements | 13 badges, +25 XP each | `ACH` 597, `checkAch` 612, display 1301 | partly |
| F25 | History | 10-week volume chart, session cards, personal records | `viewHistory` 1354, `volumeChart` 1339 | no |
| F26 | Units | lb or kg label and step sizes | 1334, 1635 | no |
| F27 | Backup file | Share sheet or download of JSON; weekly reminder card | `backup` 818, `backupFile` 823, `backupReminder` 810 | yes |
| F28 | Import / Reset | Import JSON replaces state; Reset erases (two-tap confirm) | 1639-1642, 1602 | partly |
| F29 | Google Drive backup | Connect, folder, auto-backup on Finish, disconnect | 836-912, 1450, 1599-1600 | yes |
| F30 | Starter content | One-time starter boss and skills | `seedStarters` 1646 | yes |
| F31 | Two-tap confirm | Instead of dialogs for destructive actions | `confirmLite` 1606 | no |
| F32 | Copy session summary | Plain-text recap to clipboard | 1428-1434, 1541-1545 | no |
| F33 | Form videos | YouTube links per move, opened in a new tab | 636-657, 1000, 1034 | yes |

Not present (searched): push or local notifications, wake lock, service worker or offline cache, web app manifest, accounts, any server.

## Rules inventory (inputs, condition, result)

| ID | Rule | Exact numbers and logic | Line |
|---|---|---|---|
| R-1 | XP constants | session 10, set 1, PR 10, achievement 25, skill 50, boss 100, lock-in 15, perfect week 25, XP Surge 15, Streak Shield (when armor full) 50 | 365 |
| R-2 | Session XP | `10 + sum(setXP) + (number of PR exercises in the session) * 10`; check-ins and conditioning replace this with their own fixed `xp` | 1398 (meta.xp 1394) |
| R-3 | Set XP / combo | `round(1 * combo)` with combo from `[1, 1.2, 1.5, 2]` -> 1, 1, 2, 2 | 368, 498 |
| R-4 | Combo step | on logging a set: if a previous set exists and the combo is still alive, step = min(previous step + 1, 3), else 0. First set of a session is step 0 | 1481-1482 |
| R-5 | Combo window | alive while `now < lastAt + restSec*1000 + (30 + grace) s`; `left = ceil((lastAt + restSec*1000 - now)/1000)`, alive when `left > -(30 + grace)`; `restSec` default 90, options 60/90/120/180; Extended Grace adds 60 s for that session; `+30s` button adds a one-off 30 s | 369, 366, 529-535, 480, 1547-1552 |
| R-6 | Guided superset rest | rest starts only after the last move of a round (`hold` is false); within a round no rest | 1486, 997-998 |
| R-7 | Levels | cost to reach level 2 = 450, level 3 = 500 more (total 950), every later level 1,200 (level 4 at 2,150; 5 at 3,350). Verified: `levelInfo(449)=1, (450)=2, (949)=2, (950)=3, (2149)=3, (2150)=4, (3349)=4, (3350)=5` | 358-359, 485-492 |
| R-8 | Level reward | reward for level L is `rewards[L-2]` or "a treat of your choice"; shown for each level above `levelSeen` | 1388 |
| R-9 | PR key | `normalizedName` (trim, lowercase) plus `\|bw` when weight is not above 0 (bodyweight tracked separately) | 495 |
| R-10 | PR score | weight > 0: `w` if reps <= 1 else `w * (1 + reps/30)` (Epley); bodyweight: reps (timed holds: seconds) | 494, 496 |
| R-11 | PR detection | during a session start from stored bests; a set is a PR if a best for its key already exists (stored or earlier in the same session) and `score > best + 1e-9`; the very first set ever for a key is not a PR, but a later heavier set of a new exercise in the same session is. XP is +10 per exercise key with at least one PR set, not per set. Stored bests update only at Finish | 500-510, 1397 |
| R-12 | Volume | `sum(w * reps * (each ? 2 : 1))` per session | 497 |
| R-13 | Boss win | at Finish, for every open boss: any set in this session with same normalized exercise and `reps >= boss reps` and (boss weight blank/0 or `set weight >= boss weight`) -> boss beaten (date), +100 XP | 1401-1405 |
| R-14 | Starter boss | once ever (`starterSeeded`): if no open boss, add "Goblet squat", reps 6, weight = best 6+ rep goblet squat or 25 lb (12 kg) plus 5 lb (2 kg), due in 28 days | 1646-1654 |
| R-15 | Skills | ticking adds 50 XP, unticking removes 50 (floor 0), deleting a ticked skill removes 50; starter skills added once if all skills are done | 1590-1596, 1652 |
| R-16 | Weekly streak (achievements only) | weeks (Monday start) with at least one session counted backwards from this week (or last week if this week is empty); one missing week per calendar month is bridged if the week before it has a session; verified: 3 prior weeks -> 3; one gap in a month -> bridged; two adjacent gaps in the same month -> stops (result 1) | 512-526 |
| R-17 | Full week | the solo days Tue, Thu, Fri, Sat (`PLAN_DAYS`) each have a session on that exact date | 622, 541 |
| R-18 | Full-week streak | count of consecutive full weeks ending at a week; an armored week neither adds nor breaks the count | 544-545 |
| R-19 | Full-week award | on Finish, if the week is full and no bonus exists for it: record bonus `{week, n, big: n % 4 == 0}`, +15 XP (added to XP on top of the session XP), chest of treats; at most one per week (verified: second call returns null) | 546-554 |
| R-20 | Prize tier | list for a big prize: `prizeTier(n) = n % 16 == 0 ? 3 : min(n/4, 3) - 1`: n=4 -> 0 ($25 cap), 8 -> 1 ($50), 12 -> 2 ($100), 16 -> 3 (over $100), 20/24/28 -> 2, 32, 48 -> 3. Non-big weeks draw from the "treats" list | 361-364, 588 |
| R-21 | Streak Armor earn | on a big full week (n multiple of 4), if armor held < 1, set armor = 1 (cap 1). Verified at week 4 | 552 |
| R-22 | Streak Armor offer | needs armor >= 1. Offer for last week if it is not full, not armored, not previously declined and the streak before it is > 0; else for this week if a solo day before today is unlogged, the week is open and last week's streak > 0 | 563-571 |
| R-23 | Streak Armor use | armor -> 0, week appended to `armoredWeeks`; that week gets no treat; "Let it go" appends to `armorSkipped` | 1529-1530 |
| R-24 | Perfect week | each day Mon-Sat (1-6) has a session on that date; once per week; +25 XP; Sunday optional | 625, 556-561 |
| R-25 | Check-in XP | boxing (Mon, Wed) 25 (alt 20); weight management (Sat) 10; sparring (Sun, optional) 15 (alt 15); logging only available on or after that day of the current week, one per day | 627-633, 1053-1054 |
| R-26 | Conditioning | 12 rounds, 20 s work, 10 s rest; each completed work phase banks `round(1 * COMBO[step])` then step +1 (cap 3); XP at finish = 10 + banked; Pause resets step to 0; Finish needs at least 1 round (max 10 + 1+1+2*10 = 32 XP) | 1081-1083, 1112-1132 |
| R-27 | Loot tiers | tier weights common 70, uncommon 25, rare 5 (re-normalised over non-empty tiers) | 1454, 1466-1467 |
| R-28 | Loot perks | after the tier is drawn: uncommon becomes a perk with chance 0.5 (XP Surge or Extended Grace equally), rare with chance 1/3 (Streak Shield); common never. Measured overall odds in PROTO-10 | 1462, 1468-1471 |
| R-29 | Perk effects | Surge: +15 XP added at the next Finish of any kind (including check-ins); Grace: +60 s combo window for the next started session (consumed at Start); Shield: armor 1, or +50 XP if armor already held; one draw per Finish (`lootOpened` +1) | 1406-1408, 1417-1420, 1515-1519 |
| R-30 | Achievements | first (>=1 session), ten (10), fifty (50), month10 (10 sessions in one calendar month), pr1 (prCount >= 1), pr10, streak4 (weekly streak >= 4), streak12, vol10k "Heavy Day" (a session volume >= 4,000 lb or 2,000 kg), boss1, lvl5 (level >= 5), loot10 (lootOpened >= 10), skill3 (3 skills done); each awards +25 XP once, checked in a loop until no new ones | 597-619 |
| R-31 | Backup due | has sessions and (never backed up or >= 7 days) | 804-808 |
| R-32 | Level-up replay | `levelSeen` default = `floor(xp/700)+1` (old curve); import without it sets `level(xp)` | 481, 1640 |

## Saved-data format

Storage uses: `localStorage` key `ironquest.v1` (lines 467, 482) and nothing else. `sessionStorage`: none. Cookies, IndexedDB: none (grep). One JSON object, written whole on every change; read on start (464-471).

Top-level fields (from `DEFAULTS`, 392-461, plus runtime):
- `xp` number; `sessions` array; `prs` object (key -> best score number); `prCount` number; `ach` object (achievement id -> date string `YYYY-MM-DD`); `lootOpened` number; `current` object or null; `unit` `'lb'|'kg'`; `bosses` array; `bonuses` array; `lastBackup` date string or null; `armor` number (0 or 1); `armoredWeeks`, `armorSkipped`, `perfectWeeks` arrays of week-start dates; `perks` array; `starterSeeded` boolean; `skills` array; `skillsV` number (2); `restSec` number (default 90, added at 480); `levelSeen` number (481); `drive` object or absent (not in backups).
- Also stored, but overwritten from the page code at every load and import (`LIST_KEYS`, 463, 468, 1640): `rewards`, `treats`, `bigTreats`, `lootTiers`. They are therefore in the backup file too (personal lists).
- `session`: `{id, date: 'YYYY-MM-DD', sets: [{ex, w, r, combo?, each?, for?}], xp, prs: number, label?, alt?: true, rounds?, tags?: string[]}` (1410; `step` and `comboBonus` are not saved).
- `current` (in-progress session, 1517): `{date, sets: [{ex,w,r,combo,step?,each?,for?}], combo: stepIndex, lastAt: epoch ms or null, grace: 0|60, day?, done: number[], cur, free, hold, swaps?: {code: name}}`.
- `boss`: `{id, name, ex, w, r, due: date|null, beaten: date|null, starter?}`; `skill`: `{id, name, done, starter?}`; `bonus`: `{week, n, big, claimed, armor?}`; `perk`: `{type: 'surge'|'grace', on: date}`; `drive`: `{folderId, folderName, fileId, lastOk}`.

Versions and migrations: no schema version (PROTO-13). Old saves: defaults spread under the saved object (468); `migrateSkills` when `skillsV < 2` (473); `levelSeen` backfill (481).

Corrupt or missing value: missing -> defaults; unparsable -> defaults, silently, and the next `save()` (at startup via `seedStarters`) overwrites the original; wrong types -> crash, blank page or an endless loop (PROTO-2). Save failure -> toast only (PROTO-16). I confirmed each by running the page.

Backup file: `iron-quest-backup-YYYY-MM-DD.json`, pretty-printed JSON of the whole state minus `drive`, with `lastBackup` set to the date (816, 825). Drive copy: `iron-quest-backup.json` (842). Import validates only that the text is valid JSON (PROTO-1); it keeps this device's `drive` link and overwrites the four reward lists with the page's own.

## What is good and should be kept

- Dates are local-date strings with Monday weeks and `setDate` day maths, which stay correct across daylight-saving changes (verified, PROTO-8). Keep the representation; add a stated time-zone rule.
- Timers compute from an end timestamp rather than counting ticks, so brief throttling does not drift (1107, 1114).
- Drive access is limited to `drive.file`, the token is memory-only, and nothing in Drive besides the app's own folder is readable (839, 845, 866-871).
- Reward lists are loaded from the code, not from the save or an import, so a hostile backup cannot change them (1640).
- Text from users (exercise names, skill and boss names, reward text) is escaped everywhere it is printed (`esc` 372), which is why only the number/date/attribute fields were exploitable.
- `save()` and the storage read are wrapped so blocked storage never crashes the page (verified).
- Destructive buttons need a second tap (`confirmLite` 1606).

## Could not confirm

- Real-device behaviour on iPhone (audio interruption, vibration, background throttling) was not tested; PROTO-6 is the code and a controlled-clock test only.
- Whether the Google API key in history is still active, or restricted, needs the owner's Google Cloud console.
- Whether the exploit path in PROTO-3 can be reached by a file she would plausibly import (for example one synced from another person) is a judgment about her use, not testable here.
- How `iron-quest-app/index.html` differs from this file is for another auditor.

## Keep-or-restart input

For my area (behaviour reference): the prototype is the right and only complete specification, and the rule table above is safe to build against. Nothing in its code structure should be copied into the new app except rule logic: the load, import, timer and rendering paths each have a defect listed above. For the keep-or-restart decision on `iron-quest-app`: its value is whether its `core/src` reproduces rows R-1 to R-32 exactly (in particular R-3 rounding, R-5 combo window, R-11 PR first-set behaviour, R-16 freeze, R-20 prize tiers, R-22 armor offer), which another auditor is checking; if it does, keeping the rules module is sound, and the page layer is the part to replace.

Housekeeping: no browser or node process of mine remains (checked after the last run; a Chromium belonging to another session's Playwright worker is running and is not mine).

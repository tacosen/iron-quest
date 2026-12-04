# Iron Quest prototype audit, 2026-12-02

This folder holds documents only. Nothing in `index.html`, the README or the repository's settings
was changed, and this branch is not meant to be merged as it stands.

The prototype was audited as the **reference** for what Iron Quest does, not as a product: it is the
only complete statement of the game, and the new app in `tacosen/iron-quest-app` is checked against
it. The overall verdict, roadmap and a plain-words summary are in that repository, on the branch of
the same name, under `docs/audit/2026-12-02/` (`README.md` and `SUMMARY.md`).

- [`01-prototype-reference.md`](01-prototype-reference.md): 33 features, 32 rules with their exact
  numbers and line references, the saved-data format, the Google Drive backup, and 18 findings
  (2 high, 5 medium, 7 low, 4 for information). Audited at commit `e1f596c`.

## What matters for the person using this app today

1. **Delete the old Google key.** A Google key was committed on 12/1 in `6097288` and removed the
   same day in `61a036b`. It is still in the history. Nobody outside can see it while this repository
   is private. The page no longer uses it, so deleting it in the Google Cloud console settles it
   (PROTO-4).
2. **Keep this repository private.** The README's GitHub Pages steps need a public repository, which
   would publish the whole history, including that key and the personal reward lists.
3. **Import replaces everything with whatever file it is given.** Any file that is valid JSON, even an
   empty one or another app's file, shows "Backup restored" and erases current progress. Pick the file
   with care, and take a fresh backup first (PROTO-1).
4. **Damaged saved data is lost quietly.** If the stored progress is damaged, the page starts fresh and
   saves over it; some damaged values freeze the page or leave it blank. Regular backups are the
   protection (PROTO-2).
5. **Only import backup files you made yourself.** A specially made backup file can run its own code
   in the page, and keeps doing so on every open (PROTO-3, proven with a harmless marker).
6. **The README says the page only contacts Google after "Connect".** It also loads fonts from Google
   on every open, and Google's sign-in script when History is opened (PROTO-5).

## What the new app should take from here

Copy the rules, and nothing else. The rules table in the report (rows R-1 to R-32) is precise enough
to build against, and the new app's rules module already matches it. The loading, import, timer and
page-drawing code each have a fault listed in the report and should not be carried over.

## How it was done

One auditor (a Claude Sonnet subagent) read the whole page and ran it in a headless browser in a
scratch copy, with no screenshots and no contact with Google. Every finding carries a line reference
or the command and its output. A coordinating Claude session confirmed the key finding against the
history itself.

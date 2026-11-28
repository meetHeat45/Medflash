# MEDFLASH v1.2 — Local-first MBBS flashcards

Mobile-first Progressive Web App built from the supplied MEDFLASH v0.6 files.

## Included
- Local-only display profile: no email, username, password, sign-in or cloud account.
- Year-wise MBBS subject library and custom subjects/decks.
- Dedicated deck question banks, clickable status tiles, separate Study Due action.
- Solved / Skip / Wrong review flow, one end-of-session retry round for wrong cards, and wrong cards due tomorrow.
- Bookmarks independent of scheduling and JSON backup/restore.
- Compact icon-only bookmark control during card review.
- Card metadata: topic, difficulty, card format, MCQ option text, tags and textbook reference.
- Global card search.
- Custom sessions: due, wrong, bookmarked, difficult, random or all.
- Exam practice mode with concealed answers until submission; MCQs with an explicitly saved correct option are automatically scored.
- Weak-topic and mistake-attempt overview.
- Light/dark/system theme, accent colour, font size and daily target settings.
- Updated service-worker cache version (v12).

## Preserve your data
The existing storage key `medflash_mvp_v1` is retained. Before deploying, export a JSON backup from your current app. Do not clear browser data or uninstall the PWA during upgrade. The first launch after deployment may need a refresh to activate the new service worker.

## Deploy
Upload `index.html`, `sw.js`, `manifest.webmanifest`, and `README.md` to the repository root, replacing files with the same names, then commit to the Pages branch. Keep your backup JSON separately.

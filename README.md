# MEDFLASH v2.0 — Local-first MBBS flashcards

Mobile-first Progressive Web App. Replace the four files in the repository root with the files in this ZIP.

## v2.0 changes
- Four primary navigation destinations: Home, Library, Study and Backup.
- Nested subdecks with parent/child relationships, pinning, rename and move.
- Parent decks aggregate cards and due counts from all descendants.
- Deck workspace supports browse-all, due study, saved/bookmarked cards, status filters and scoped search.
- Progress reports use existing review history for accuracy, daily/weekly/monthly activity, streaks and weak-topic summaries.
- Study-time tracking starts with this release; historical study time is not available.
- Anki `.apkg` import for basic and cloze note content, with duplicate skipping and an import confirmation. The importer loads JSZip and sql.js from a CDN, so first-time APKG import requires internet access. Complex note templates, scheduling metadata, rich formatting and media are not preserved in this release; review the import result before relying on it.
- Existing spaced repetition, wrong/skip/solved flow, retry round, bookmarks, local profile, subjects, custom sessions, exam mode, themes, JSON backup/restore and global search remain in the app.

## Data safety
- The existing local storage key `medflash_mvp_v1` is retained.
- Existing deck IDs and card-to-deck references are preserved. Existing flat decks migrate to top-level decks; new `parentId` and `pinned` fields are added non-destructively.
- Export a JSON backup before deploying. Do not clear browser data or uninstall the PWA during upgrade.
- JSON restore remains a replace operation; read the confirmation carefully.

## Android deployment
1. In MEDFLASH, open Backup and export JSON. Keep that file separately.
2. Open the GitHub repository in your browser and navigate to the repository root.
3. Replace `index.html`, `sw.js`, `manifest.webmanifest` and `README.md` with the four files from this ZIP.
4. Commit the changes to the Pages branch and wait for the Pages deployment to finish.
5. Open the live site, refresh once, and allow the new service worker to activate. If the old app remains visible, close its tab and reopen the site; do not clear site data.
6. Confirm your decks/cards are present before continuing.

## Notes
- The subject library contains 20 predefined MBBS subjects plus custom subjects.
- APKG support is intentionally limited to basic/cloze front/back text. Image/audio media, custom templates and advanced note types are not fully supported. Use AnkiDroid for decks requiring those features.
- The app is local-only; no email sign-in, cloud account or cross-device sync is included.

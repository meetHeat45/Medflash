# MEDFLASH v2.1

Mobile-first, local-first flashcard PWA for MBBS and NEET PG preparation.

## Included in this build

- Four primary navigation destinations: Home, Library, Study and Backup.
- Nested decks and subdecks, aggregate deck counts, deck opening, pinning, rename/move and deletion through an in-app menu and branded dialogs.
- Card editing and deletion; no browser prompt/confirm is used for the updated deck/card workflows.
- Anki `.apkg` import entry point directly in the Create Flashcards screen and Backup screen. Import checks duplicate front/back pairs, lets you keep the Anki deck structure or choose a destination deck, and reports imported/skipped cards.
- Local welcome/trial activation gate before entering the app. This is a local trial flag only, **not identity verification**; it does not authenticate a person or protect data from someone with access to the same browser/device.
- Expanded local profile with daily target shortcut.
- Progress reports: daily/7-day/30-day review counts, correct/wrong/skipped, overall accuracy, streak, deck progress, weak topics, 28-day activity grid, and tracked study time.
- Daily and total study time tracking starts with this release. It counts time while the Study screen is visible and the page is foregrounded. Historical time cannot be reconstructed.
- JSON backup includes decks, cards, reviews, preferences and local profile. Existing storage key `medflash_mvp_v1` is retained; the upgrade does not intentionally clear existing local data.
- Service-worker cache updated to `medflash-v14`.

## Anki import limitations

The importer uses JSZip and sql.js from a CDN on first use, so an internet connection is needed to load those libraries. It supports basic notes and simple cloze extraction. It does **not** promise full Anki compatibility: media files, advanced note templates, complex cloze layouts, scheduling/review metadata and all formatting may not be preserved. Export a MEDFLASH JSON backup before importing or making major changes.

## Android / GitHub Pages deployment

1. In the current MEDFLASH app, export a JSON backup first.
2. Download and extract `MEDFLASH_v2.1_complete.zip`.
3. In the GitHub repository, replace the four root files with the files from the ZIP: `index.html`, `sw.js`, `manifest.webmanifest`, and `README.md`.
4. Commit the changes and wait for GitHub Pages to deploy.
5. Open the site, allow the new service worker to update, then refresh. If the old interface remains, close the PWA/browser tab and reopen the site after deployment.
6. Check existing decks/cards and progress before deleting the backup.

## Data and privacy

The app stores its library and profile locally in the browser on this device. There is no email, phone, password, cloud account or cross-device sync. Clearing browser/site storage can remove local data; keep JSON backups.

## Validation performed

JavaScript syntax, manifest JSON parsing, ZIP integrity and archive contents are checked before delivery. A live browser/device end-to-end test has not been performed; please verify on your Android device after deployment.


## v2.1.1 update — welcome gate removed

The trial welcome/activation screen has been removed. MEDFLASH now opens directly to the app. No trial activation key, login, or verification step is required. Existing local profile, decks, cards, review history, and progress data are not cleared. Service-worker cache updated to v15.


## Navigation update (v2.1.1)
- Progress reports are now a primary bottom-navigation item and desktop sidebar item.
- Browser Back is handled inside MEDFLASH for in-app screens and deck details; the first Back press at the app root stays in MEDFLASH.
- Service worker cache updated to medflash-v16.

## v2.1.2 update
- Bottom navigation has five destinations: Home, Library, Study, Progress and Backup.
- The Study screen now starts with a scope picker. Choose all decks, a subject/parent deck, or any nested deck/subdeck; the due and total card counts update before starting.
- Browse All Cards now uses full-width question text, with status and Edit/Open/Delete actions on a separate row to prevent narrow-column wrapping on mobile.
- APKG import now asks for a subject/parent deck and then an existing child subdeck (or direct placement in the parent). Choosing to preserve the Anki deck structure remains available.
- Trial/login gate remains removed. The app opens directly.
- Service-worker cache updated to `medflash-v17`.


## v2.1.3 Home dashboard update
- Replaced the Home screen's Your decks list with Continue studying, Today's study plan, and Weak topics.
- Continue studying remembers the most recently selected deck locally; if none is recorded, it starts the all-library due session.
- Daily target progress uses the existing review history and configured daily target.
- Weak topics are derived from saved wrong-attempt counts and topic/tag metadata; no synthetic review data is created.
- Service worker cache updated to medflash-v18.

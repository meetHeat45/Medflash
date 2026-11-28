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


## v2.1 follow-up: study scope, progress navigation and APKG destination
- Study now includes a subject/deck selector with nested subdecks. Selecting a scope refreshes the due-card queue and displays due and total card counts, including descendants.
- Progress is available as a permanent fifth bottom-navigation item and as a desktop navigation item.
- APKG import destination choices show the deck hierarchy so cards can be placed into an existing subject, deck or nested subdeck, or retain the Anki hierarchy. Duplicate and unsupported-card counts remain reported.
- Existing local storage key `medflash_mvp_v1` is retained. No storage clearing or migration reset is performed by this update.

## Validation
JavaScript syntax, manifest JSON, ZIP integrity and required file presence were checked. Live Android/GitHub Pages end-to-end testing has not been performed. Export a JSON backup before deployment.

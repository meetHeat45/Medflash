# MEDFLASH — Mobile Flashcard PWA

Mobile-first, local-first flashcard workspace for MBBS and NEET PG preparation.

## Included in this build

- Home, Library, Study, Progress and Backup navigation.
- Nested decks and subdecks with deck management through the three-dot menu.
- Study scope selector for any subject, deck or nested subdeck, with live due and total card counts. Parent scopes include descendant decks.
- Progress reports with daily, weekly and monthly review summaries, accuracy, streaks, weak topics, activity and tracked study time.
- Full-width, more readable question-bank cards with status and a clear Open card action.
- APKG import with duplicate detection, tag retention where supported, a destination preview, and options to preserve Anki deck hierarchy, select an existing destination, or create a new subject/deck/subdeck.
- Android/browser Back navigation between app screens.
- Local profile and preferences. No email, username, password login, cloud account or cross-device sync.
- JSON backup and restore for decks, cards, review history, preferences and local profile.

## APKG import notes

The importer uses JSZip and sql.js from CDNs, so the first import requires an internet connection. Basic notes and simple cloze notes are supported. Media files, advanced templates, complex cloze layouts, scheduling/review metadata and all formatting are not guaranteed to transfer. Duplicate front/back pairs are skipped. Always export a MEDFLASH JSON backup before importing.

When preserving the Anki hierarchy, deck names separated by `::` are recreated as nested MEDFLASH decks. When selecting an existing or new destination, imported cards are placed in that selected deck. The import dialog reports supported new cards, duplicates and unsupported/empty cards before import.

## Data preservation

The app retains the existing local storage key `medflash_mvp_v1` and existing IndexedDB database. This update does not intentionally clear localStorage or IndexedDB. Do not clear browser/site data during deployment. Export a JSON backup before upgrading.

## Android / GitHub Pages deployment

1. Open MEDFLASH and export a JSON backup.
2. Download and extract the ZIP.
3. In the GitHub repository, replace the four root files with `index.html`, `sw.js`, `manifest.webmanifest` and `README.md`.
4. Commit the changes and wait for GitHub Pages to deploy.
5. Reopen the website or installed PWA and refresh to load the updated service worker.
6. Check that your decks, cards, review history and settings are still present before deleting your backup.

## Validation

The JavaScript syntax, manifest JSON, ZIP integrity and required archive contents are checked before delivery. A live Android device/GitHub Pages end-to-end test has not been performed. Please verify the upgrade on your device.


## v2.2 interface updates
- Home displays only top-level decks; nested subdecks appear beneath their parents and can be expanded/collapsed.
- Home parent deck counts include descendant cards and due cards.
- Study has separate parent-deck and subdeck scope selectors.
- Bottom navigation contains Home, Library, Study and Progress only. Import/export, APKG import, Subject Library, Bookmarks and Study Tools are accessible from the profile avatar menu.
- Existing local storage keys and card/review data are preserved. Export a JSON backup before replacing files.

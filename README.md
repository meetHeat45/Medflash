# MEDFLASH v0.4

Mobile-first flashcard PWA with local-first storage and a prominent mobile backup entry.

## Review controls
- **Solved:** schedules a new card for 1 day; later reviews use the card interval multiplied by its ease factor.
- **Wrong:** resets the card's interval and schedules it for tomorrow; records a lapse.
- **Skip:** leaves the card's due date and learning progress unchanged; it is omitted from the current session.
- No minute-based learning steps or Again/Hard/Good/Easy buttons.

## Backup & restore
- On mobile, tap **Backup** in the bottom navigation.
- Tap **Export backup (JSON)** and save the downloaded `medflash-backup.json` file.
- To restore, tap **Import JSON** and select a previously exported MEDFLASH JSON backup. Import replaces the current local library after confirmation.
- CSV export is available for card text only; JSON includes decks, cards, review history and scheduling fields.

## Storage and deployment
- IndexedDB persistence with migration/restore from the existing `medflash_mvp_v1` localStorage library.
- localStorage fallback remains enabled.
- Upload the contents of this folder to the root of the GitHub repository and commit. GitHub Pages Actions will publish the update.

## Important
Use the same device and browser for migration. Do not clear browser site data during the upgrade. Export a JSON backup before updating. Cloud sync and APKG import/export are not included.

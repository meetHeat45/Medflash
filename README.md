# MEDFLASH MVP

Mobile-first, responsive flashcard PWA prototype. No build step or external dependencies.

## Run locally

Serve this directory over HTTP (service workers require localhost or HTTPS):

```bash
python -m http.server 8000
```

Open http://localhost:8000 in a browser.

## Included
- Responsive dashboard and deck manager
- Create decks and flashcards
- Due-card review flow with Again / Hard / Good / Easy scheduling
- Local persistence in browser localStorage
- JSON backup import/export and CSV export
- Basic PWA manifest and service worker shell cache

## MVP limitations
- Local-only data; no account or cloud sync yet
- SM-2-inspired simplified scheduling, not a full Anki scheduler
- No APKG import/export, media sync, cloze deletion, or multi-device sync yet
- Browser localStorage is not as robust as IndexedDB; migrate before production

## Next architecture steps
1. Replace localStorage with IndexedDB (Dexie) and versioned migrations.
2. Add Supabase Auth + Postgres sync with per-user ownership and conflict handling.
3. Add media storage, image occlusion, cloze cards, and Anki package import/export.
4. Add automated tests for scheduling, import validation, and offline behavior.

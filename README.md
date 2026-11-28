# MEDFLASH v0.6 — Complete Upgrade

Mobile-first flashcard PWA. Upload the four files in this folder to the root of the existing GitHub repository, replacing files with the same names. Keep your JSON backup before upgrading.

## Included
- Compact home header and responsive dashboard
- Profile menu, local prototype account registration/sign-in, and account details
- Local appearance preferences: light/dark/system, accent colour, font size, daily target
- Deck question bank with clickable All/Solved/Skipped/Wrong/Bookmarked statistic tiles (no duplicate filter row)
- Separate Question Bank and Study Due actions
- Solved/Skip/Wrong review flow; wrong cards retry once at end of session and remain due tomorrow
- Bookmarks independent of review status
- JSON backup includes decks, cards, review history, preferences and display profile; restore remains compatible with earlier JSON backups

## Important limitations
- Account creation/sign-in is a local-device prototype only. It is not secure authentication, does not protect data from someone with device/browser access, and does not sync between devices. Do not use a real or reused password. Production release requires server-side authentication and per-user database access.
- Data remains in this browser/device. Export JSON before clearing browser data or changing devices.
- Existing cards and decks are preserved by retaining the same local storage key and JSON structure.

## Deploy
Upload `index.html`, `sw.js`, `manifest.webmanifest`, and `README.md` to the repository root and commit to `main`. The GitHub Pages workflow should use `actions/upload-pages-artifact@v4`.

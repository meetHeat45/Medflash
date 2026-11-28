# MEDFLASH v0.5

Mobile-first flashcard PWA. Upload the contents of this folder to the root of the GitHub Pages repository, replacing the existing files.

## v0.5 changes
- Solved / Skip / Wrong review controls only.
- Wrong cards are scheduled for tomorrow and added to one end-of-session retry round. A wrong answer during the retry round does not loop again.
- Bookmark toggle on review cards.
- Saved/Bookmarks section with Study and Remove actions.
- Bookmark state is included in JSON export/import because it is stored on each card.
- Existing localStorage key and IndexedDB database are retained for migration compatibility.

Before replacing files, export a JSON backup. Use the same browser and do not clear site data during the update.

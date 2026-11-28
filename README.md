# MEDFLASH v0.5.3 — Deck Navigation Fix

This patch makes opening a deck navigate directly to its question-bank screen. The deck detail view is activated explicitly before its contents render. The question bank includes All, Solved, Skipped, Wrong and Bookmarked filters; individual cards open separately for study. Study due remains a separate action.

## Deploy on GitHub Pages
Upload and commit all files in this folder to the repository root, replacing the existing files. Wait for the Pages Actions workflow to succeed, then close and reopen the website. The service-worker cache version is incremented to force updated assets.

Keep a JSON backup before replacing files. Do not clear browser site data.

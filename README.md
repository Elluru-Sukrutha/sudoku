# Sudoku PWA

A clean, installable **Sudoku** web app built with HTML, CSS, and vanilla JavaScript. Play in your browser or install it as a Progressive Web App (PWA) for offline play on desktop and mobile.

## Features

- **Three Difficulty Levels:** Choose between **Easy**, **Medium**, and **Hard** puzzles.
- **Keyboard & On-Screen Controls:** Type digits `1`–`9`, use arrow keys to move across cells, press `Backspace`/`Delete`/`0` to clear, or tap the on-screen number pad.
- **Smart Highlights & Mistake Tracking:** Highlights the selected cell's row, column, 3x3 box, and matching numbers while tracking mistakes and elapsed time (`MM:SS`).
- **Installable & Offline Ready (PWA):** Includes a Web App Manifest (`manifest.json`) and Service Worker (`sw.js`) for standalone app-like installation and offline caching.

## Project Structure

```text
.
├── index.html      # Game UI, puzzle generator, and PWA registration
├── manifest.json   # PWA metadata, theme colors, and app icon
├── sw.js           # Service worker for offline asset caching
└── README.md
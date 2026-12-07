# Word Search Adventure

A touch-friendly word-search game designed for iPad and other browsers.

## Current prototype

- 10×10 letter grids.
- Find words by dragging from the first letter to the last.
- Supports all 8 straight-line directions.
- Clues are text-based; illustrations are not required to solve them.
- A sheet is cleared when all 10 words are found.
- Completed sheets are excluded from future random selection.
- Today and lifetime clear counts stay visible.
- Progress and completion dates are saved in the browser's LocalStorage.

## Run locally

Open `index.html` in a modern browser, or serve this directory with any static HTTP server.

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the repository root on pushes to `main`.

In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if it is not already configured.

## Progress storage

Progress is local to the browser and device. Clearing browser website data or switching devices/browsers will not transfer progress. There is no account or server-side sync in this prototype.

## Adding puzzles

Add puzzle objects to the `PUZZLES` array in `index.html`. Each puzzle needs a unique `id`, a `title`, ten `[WORD, clue] ` pairs, and a 10×10 `grid`. Validate every target word in all eight directions before publishing.

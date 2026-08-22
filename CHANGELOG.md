# Araw-Araw na Gabay v1.4

## Visual identity
- Refreshed logo using a Bible, mountain sunrise, cross, dove and leaf motif.
- Updated PWA icons at 192px and 512px.
- Added favicon and Apple touch icon.
- Added the new logo mark to the mobile header.

## Backgrounds
- Removed dependency on SVG backgrounds.
- Uses `assets/backgrounds/bg-001.webp` through `bg-030.webp`.
- Background rotates by day and no longer depends on the old `content.json` background filename.
- Day 230 uses `bg-020.webp`.

## PWA
- New service-worker cache: `aag-final-1-4`.
- Network-first shell updates.
- Old background references removed from the service worker.

## Content
- Preserved the existing 365-day devotional content.
- Preserved KJV Scripture retrieval and caching.
- Preserved horoscope, calendar, saved readings, progress, search and sharing.

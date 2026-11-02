[🇬🇧 English](Features) | [🇻🇳 Tiếng Việt](Features-VI)

# Features

## Music player

The current player interface includes:

- Song title and artist display.
- Album-art / disc background area.
- HTML audio playback.
- Play / pause control.
- Previous and next track controls.
- Seek bar and current / total time display.
- Automatic move to the next track when the current track reaches its end.

The playback logic in `jscript.js` reads the playlist from `song.js` using the `songs` array.

## Site navigation

The navigation in `index.html` links to:

- `index.html` — Music player.
- `maintenance.html` — Maintenance & Bug Report.
- `changelog.html` — Version changelog.

## Theme control

The main navigation contains a **Dark Mode** button with the ID `changeColorBtn`. The theme behavior is implemented through the maintenance JavaScript / CSS files; verify the current implementation in `maint.js` and `maint.css` when modifying it.

## Scope notes

This wiki does not claim that user accounts, server-side storage, streaming services, search, or playlist editing are implemented. Add those features to this page only after they exist in the source code.

[🇬🇧 English](Project-Overview) | [🇻🇳 Tiếng Việt](Project-Overview-VI)

# Project Overview

## Purpose

LTWEB is a front-end website demo centered on a music player. Its main page presents a song title, artist, disc / cover area, playback progress, and previous / play-pause / next controls.

The interface also links to two supporting pages:

1. **Maintenance & Bug Report** — maintenance and bug-report information.
2. **Changelog** — the project's version history.

## Technology

| Technology | Role |
|---|---|
| HTML5 | Page structure and the native `<audio>` element |
| CSS3 | Layout, player styling, and visual states |
| JavaScript | Playlist selection and playback controls |
| Font Awesome 4.7 | Playback and information icons |
| GitHub Pages (if enabled) | Static website hosting |

No front-end framework or build system is evident in the current repository structure.

## Main entry point

`index.html` is the music-player page. It loads `style.css`, `maint.css`, `song.js`, `jscript.js`, and `maint.js`.

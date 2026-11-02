[🇬🇧 English](Project-Structure) | [🇻🇳 Tiếng Việt](Project-Structure-VI)

# Project Structure

The following list reflects the files visible in the repository.

```text
LTWEB/
├── .github/
│   └── workflows/
├── images/
├── music/
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── style.css
├── jscript.js
├── song.js
├── maintenance.html
├── maint.css
├── maint.js
└── changelog.html
```

## Important files

| File / folder | Responsibility |
|---|---|
| `index.html` | Main music-player page and page navigation |
| `style.css` | Main player appearance |
| `jscript.js` | Playback controls, track switching, progress and time display |
| `song.js` | Playlist data consumed by `jscript.js` |
| `images/` | Image assets used by the website |
| `music/` | Audio assets used by the playlist |
| `maintenance.html` | Maintenance / bug-report page |
| `maint.css` | Styling shared with maintenance-related pages |
| `maint.js` | Maintenance-page and theme-related behavior |
| `changelog.html` | Version history page |
| `.github/workflows/` | GitHub Actions workflow files |

Keep file and folder names consistent with the paths referenced in HTML, CSS, and JavaScript. On web hosting, paths may be case-sensitive.

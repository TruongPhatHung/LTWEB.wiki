[🇬🇧 English](Setup-and-Run) | [🇻🇳 Tiếng Việt](Setup-and-Run-VI)

# Setup and Run

## Requirements

- A modern web browser (Chrome, Firefox, Edge, or Safari).
- Git, if you want to clone the repository.
- A local static web server is recommended for testing. No Node.js installation is required by the current static front-end structure.

## Clone the repository

```bash
git clone https://github.com/TruongPhatHung/LTWEB.git
cd LTWEB
```

## Run locally

### Option A — open the page

Open `index.html` in your browser.

### Option B — use Visual Studio Code Live Server

1. Open the repository folder in Visual Studio Code.
2. Install / enable the **Live Server** extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

A local server is useful for avoiding browser restrictions that can affect local media files.

## Verify the project

1. Open the main page.
2. Confirm that the song title and artist appear.
3. Press Play and confirm audio starts.
4. Test Pause, Previous, and Next.
5. Drag the seek bar and check the displayed playback time.
6. Open the maintenance and changelog pages.
7. Test the theme button.

If a track does not play, check its path in `song.js` and confirm that the referenced file exists in the repository.

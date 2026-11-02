[🇬🇧 English](Troubleshooting) | [🇻🇳 Tiếng Việt](Troubleshooting-VI)

# Troubleshooting

## The page is blank or unstyled

- Confirm `style.css` and `maint.css` are in the expected location.
- Check the browser developer console for 404 errors.
- Verify that the file names and letter casing match the HTML references.

## Audio does not play

- Confirm the audio file exists under `music/`.
- Verify the `path` value in `song.js`.
- Try a supported audio format such as MP3.
- Check the browser console and Network tab for failed requests.

## The song title or artist is missing

- Confirm `song.js` loads before `jscript.js` in `index.html`.
- Confirm the playlist variable is named `songs`.
- Check each song object for `name` and `artist`.

## Seek bar or duration is not correct

- Confirm the audio file is valid and has readable metadata.
- Test using a local web server rather than opening the HTML file directly.
- Inspect the browser console for JavaScript errors.

## Dark Mode button does not work

- Confirm `maint.js` is loaded.
- Confirm the button ID is `changeColorBtn`.
- Confirm the theme CSS selectors in `maint.css` match the classes or attributes changed by JavaScript.

## Still stuck?

Create an issue in the repository and include:
- Browser and operating system.
- Steps to reproduce.
- Expected behavior and actual behavior.
- Console errors (if any).
- A screenshot, when useful.

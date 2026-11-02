[🇬🇧 English](Music-Data) | [🇻🇳 Tiếng Việt](Music-Data-VI)

# Managing the Music Playlist

## Where playlist data lives

The playlist is defined in `song.js`. The player logic in `jscript.js` expects a global array named `songs`.

Each song object is expected to provide the fields used by `setSong()`:

```javascript
{
    name: "Song title",
    artist: "Artist name",
    path: "music/song-file.mp3",
    image: "images/cover-image.jpg"
}
```

Use the same property names (`name`, `artist`, `path`, and `image`) because `jscript.js` reads those exact properties.

## Add a song

1. Copy the audio file into `music/`.
2. Copy its cover image into `images/`.
3. Add a new object to the `songs` array in `song.js`.
4. Set `path` and `image` to the correct relative paths.
5. Save and refresh `index.html`.
6. Test playback and track navigation.

## Example playlist entry

```javascript
const songs = [
    {
        name: "Example Song",
        artist: "Example Artist",
        path: "music/example-song.mp3",
        image: "images/example-cover.jpg"
    }
];
```

If `song.js` already declares `songs`, edit that existing array rather than declaring it a second time.

## Common problems

- **Audio does not load:** check the file name, extension, relative path, and capitalization.
- **Cover image is missing:** check the `image` path and ensure the image exists.
- **Next / Previous behaves unexpectedly:** confirm the playlist is an array and contains at least one valid entry.
- **Duration displays incorrectly:** wait for the audio metadata to load; test with a valid audio file.

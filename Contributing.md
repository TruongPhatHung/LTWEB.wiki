[🇬🇧 English](Contributing) | [🇻🇳 Tiếng Việt](Contributing-VI)

# Contributing

Contributions are welcome. Keep changes focused and make sure the website still works as a static front-end project.

## Workflow

1. Fork the repository.
2. Clone your fork.
3. Create a feature branch.
4. Make a focused change.
5. Test the affected page in a browser.
6. Commit and push your changes.
7. Open a Pull Request describing the change.

## Example Git commands

```bash
git switch -c feature/your-change

git add .
git commit -m "Add your change description"

git push -u origin feature/your-change
```

## Guidelines

- Preserve the existing HTML / CSS / JavaScript structure unless a refactor is needed.
- Use relative paths for local images, audio, stylesheets, and scripts.
- Keep names consistent across HTML IDs, CSS selectors, and JavaScript.
- Avoid adding large media files unless they are required by the project.
- Test navigation, playback, and responsive layout before submitting.
- Update the changelog and wiki when behavior or project structure changes.

## Bug reports

A useful bug report includes the browser, steps to reproduce, expected result, actual result, and any console error.

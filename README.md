# Mafia Game Proposal

A slide presentation, built as a web page, proposing a game of Mafia as the fun-time activity at a youth conference. It covers the idea, a summary of the activity and how it would run.

## Using it

Open `index.html` in a browser. Move between slides with the Previous and Next buttons, the navigation dots, or the arrow keys. A progress bar along the top shows how far through you are.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The slides |
| `style.css` | Styles |
| `script.js` | Slide navigation, progress bar and keyboard controls |
| `.github/workflows/static.yml` | Deploys the page to GitHub Pages |

Some slides load GIFs from Giphy, so they need an internet connection to show.

## Deployment

Every push to `main` runs `.github/workflows/static.yml`, which publishes the repository root to GitHub Pages.

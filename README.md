# Khaospunk — Play the Album

A browser-based rhythm game prototype. Notes are charted from real beat/onset
detection on the track (not random placement) — bass-heavy hits land in the
low lanes, bright/cymbal-y hits land in the high lanes.

## Play
Open `index.html` in any browser, or visit the GitHub Pages link once enabled.

**Controls:** D F J K, or 1 2 3 4, or tap the on-screen lanes.

## Deploy via GitHub Pages
1. Push this repo to GitHub
2. Settings → Pages → Source: `main` branch, root folder
3. Live in ~1 minute at `https://<username>.github.io/<repo-name>`

## Notes
- Track audio is embedded directly in `index.html` (~9.4MB), so the file is
  fully self-contained — no separate asset hosting needed.
- Swap in a new track by re-running the chart-generation script against a
  different mp3 and re-injecting into the HTML template.

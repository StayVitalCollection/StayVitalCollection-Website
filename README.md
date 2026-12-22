# StayVitalCollection-Website
Website for StayVital Collection

## Editing and deploying

GitHub Pages serves the `main` branch as is and does not run a build, so the built files in `assets/` are committed.

stayvitalcollection.com does not point at GitHub Pages. As of December 2026 its DNS points to a Replit app, so merging here does not change that site.

1. Edit `src/App.jsx`.
2. Run `npm ci` once, then `npm run build`.
3. Commit `src/` and `assets/` together. Merging to `main` updates the GitHub Pages copy only.

Never put an API key in `src/`: everything there ships to visitors' browsers.

# 🐾 PawChef — GitHub-Ready Enhanced Build

This folder is ready to upload to a GitHub repository and publish with GitHub Pages.

## Files
- `index.html` — complete PawChef React 18/Babel app
- `manifest.json` — PWA manifest
- `sw.js` — service worker for app-shell offline fallback
- `icon-192.png` — PWA icon
- `icon-512.png` — PWA / maskable icon
- `apple-touch-icon.png` — iPhone/iPad home-screen icon
- `favicon.png` — browser tab icon

## Publish with GitHub Pages
1. Create a new GitHub repository (for example `pawchef`).
2. Upload every file in this folder to the repository root.
3. In GitHub open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then save.
6. Wait for GitHub to show the published site URL, then open that URL in Safari on your iPhone.
7. In Safari tap **Share → Add to Home Screen** to install PawChef as a PWA.

## Anthropic API key
On first use, enter your Anthropic API key in PawChef. This prototype stores the key in browser `localStorage` and calls Anthropic directly from the browser. That is acceptable for private testing, but a public/commercial release should move the API call behind a secure server-side proxy.

## Updating the app
Replace the changed files in the GitHub repository. The included service worker uses a network-first strategy for same-origin files so updates should appear promptly. If iPhone Safari still shows an old installed version, fully close and reopen the app; if necessary remove and re-add the Home Screen app.

## Nutrition note
The enhanced PawChef nutrition screen is a screening layer over structured nutrient values returned with the generated formulation. It is not laboratory verification or veterinary approval. A production version should calculate nutrients from a trusted ingredient-composition database and validate them against the appropriate canine nutrient profile.

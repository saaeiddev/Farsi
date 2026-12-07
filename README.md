# Farsi — Love in Persian

An immersive, interactive Persian-language experience about **عشق** — love through Persian poetry, vocabulary, and personal expression.

## Experience

- A procedural 3D heart, orbiting light rings, floating petals, and ambient particles.
- Responsive Persian-first interface with right-to-left typography.
- Interactive poetry selections featuring Hafez, Saadi, and Rumi.
- A small Persian love vocabulary explorer.
- A personal letter builder that previews the visitor's message as a letter.
- Optional soft ambient tones generated in the browser (only after the visitor enables sound).

## Built with

- HTML, CSS, and vanilla JavaScript
- [Three.js](https://threejs.org/) for the real-time 3D scene
- Google Fonts: Vazirmatn and Noto Naskh Arabic

## Run locally

Open `index.html` in a modern browser with an internet connection. Three.js and the web fonts are loaded from their public CDNs.

## Publish with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. After GitHub Pages finishes deploying, the project will be available at:

   https://saaeiddev.github.io/Farsi/

The 3D scene gracefully falls back to the page's visual background when WebGL or the Three.js CDN is unavailable; the poetry, vocabulary, and letter interactions remain available.

---

Created by **AMIR SAEID DEHGHAN**.

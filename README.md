# Punjabi 3D Studio

A free, mobile-friendly browser prototype for previewing a stylized 3D Punjabi character and planning episode scenes.

## Open it
- GitHub Pages deployment is configured in `.github/workflows/pages.yml`.
- In GitHub, open **Settings → Pages** and ensure **Build and deployment → Source** is set to **GitHub Actions**.
- After the workflow completes, visit: https://mrburri880-coder.github.io/Punjabi/

## Included
- Browser-based 3D character preview using Three.js (loaded from jsDelivr CDN).
- Character style, scene background, and simple motion controls.
- Punjabi dialogue field and device speech synthesis where a Punjabi voice is installed.
- Episode scene notes, copy script, and save preview image.

## Important limitations
This is a starter prototype, not a full animation production pipeline. It does not yet export a 10–12 minute video, generate professional character rigs, provide phoneme-level lip sync, or render cinematic scenes. The current character is a procedural placeholder. Three.js requires an internet connection. Speech voices depend on the device/browser.

## Roadmap
1. Add original character models and rigging.
2. Add timeline, keyframes, and scene sequencing.
3. Add recorded/generated Punjabi voice tracks and accurate lip sync.
4. Add a server/cloud render pipeline for MP4 export.
5. Add project save/load and reusable character assets.

No paid API key is required for this prototype.
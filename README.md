# Sheru Bhai Punjabi 3D Studio

A free, browser-based Punjabi character animation prototype hosted on GitHub Pages.

## Open
https://mrburri880-coder.github.io/Punjabi/

## Features
- Procedural Three.js 3D Sheru Bhai character preview.
- Character style, facial expression, gestures, movement and scene presets.
- Punjabi dialogue playback through voices available in the device browser.
- Episode script split into scenes with subtitles and sequential playback.
- Save project settings locally in the current browser.
- Export a JSON project backup.
- Save a PNG still.
- Record a video in MP4 or WebM when supported by the browser.
- Optional microphone audio in recordings, so the creator can read dialogue aloud.
- Installable PWA app shell and basic offline page caching.

## iPhone use
1. Open the Pages link in Safari.
2. Tap **Share** → **Add to Home Screen** to install the studio.
3. Write Punjabi dialogue or add one paragraph per scene.
4. Tap **Play episode** to preview scenes and subtitles.
5. For voice in the exported video, enable **Record microphone audio**, start recording, and read the dialogue aloud.
6. Stop and save the recording. The browser decides whether MP4 or WebM is supported.

## Notes and limitations
- This is a procedural 3D browser studio, not a photorealistic CGI film renderer.
- Speech playback uses voices installed in the device/browser. Punjabi voice availability varies.
- Browser speech-synthesis playback is not automatically embedded in the canvas recording. Use the optional microphone track to record spoken dialogue.
- Three.js is loaded from a CDN, so first load and 3D rendering require an internet connection. The app shell itself is cached by the service worker.
- No paid AI credits or external AI video API are used.

## Ready-made episode: Pind Da Paani

A complete original 12-scene Roman Punjabi episode script is available at:
[episodes/sheru-bhai-pind-da-paani.txt](./episodes/sheru-bhai-pind-da-paani.txt)

To use it in the studio:
1. Open the GitHub Pages studio in Safari.
2. Copy the episode text from the script file, then paste it into **Episode script / scene notes** (remove the scene headings if you want only spoken dialogue).
3. Preview with **Play episode**.
4. For a recording, enable **Record microphone audio**, tap **Record video**, read the dialogue aloud at a steady pace, then tap **Stop & save**.
5. The studio records the current 3D preview; record each scene/section separately if the iPhone browser becomes slow, then join the clips in a free editor.

Important: browser text-to-speech is not embedded in the video recording. For a finished narrated video, record the spoken lines through the microphone option. The current character animation is a procedural prototype, not cinematic CGI.

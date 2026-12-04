# Video Editor

A single-file, in-browser video editor (timeline, in-app voice-over, text, effects, export).
Everything runs on your device; nothing is uploaded.

## Put it on GitHub Pages

**Option A: add to your existing site repo** (e.g. `anirban32129.github.io`)
1. Open the repo on github.com, then **Add file, Upload files**.
2. Upload `video-editor.html` to the main folder (do NOT name it `index.html`, that would replace your homepage).
3. Commit. After about a minute open `https://<your-username>.github.io/video-editor.html`.

**Option B: new repo just for the editor**
1. Create a repo, upload `video-editor.html` and rename it to `index.html`.
2. Settings, Pages, Deploy from branch `main` / root.
3. Open `https://<your-username>.github.io/<repo-name>/`.

## Microphone
Open the editor from the `https://` address (not from a file on your phone). Chrome asks once for microphone permission; tap **Allow**.

## Notes
- Needs internet for Google Fonts and the map/MP4 libraries (loaded from jsDelivr).
- Use headphones when recording a voice-over while the video plays.

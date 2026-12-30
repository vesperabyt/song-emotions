# Song Emotions

**▶ Live demo:** https://song-emotions.pages.dev/

> Upload a song and watch its mood change every five seconds.

Song Emotions analyses an audio file entirely in your browser and estimates the emotion of each five-second section from sound features such as tempo, musical key, energy, brightness, bass, noisiness and rate of change — not from the lyrics. The result is shown as a colour-coded emotion timeline with a summary, a final verdict and an illustrated guide to every emotion the tool can detect.

## Features

- Drag-and-drop or click-to-choose audio upload; your song never leaves your device
- Emotion estimate for every 5-second block, shown as an interactive timeline — tap a block to play from there
- Built-in player with replay and a reveal mode that follows playback
- Emotion guide and plain-English 'music basics' explanations (key, major vs minor, tempo, energy, brightness and more)
- Record the visualisation as a video, export a PDF report, or export a standalone HTML file

## How to use

1. Open the live demo (or `index.html` locally).
2. Click the drop zone or drag an audio file onto it.
3. Wait for the analysis, then press Play and watch the mood change along the timeline.
4. Tap any timeline block to jump to that moment, or open the Summary for the final verdict.
5. Use Record, PDF or Export HTML to save and share the result.

## Run locally

No build step and no dependencies. Clone the repository and open `index.html` in any modern browser:

```bash
git clone <this-repo-url>
cd <repo-folder>
# then simply open index.html, or serve it:
python3 -m http.server 8000
# visit http://localhost:8000
```

## Tech

Vanilla HTML, CSS and JavaScript in a single self-contained file. Everything runs fully client-side in the browser — there is no backend, no account and no tracking, and your files never leave your device.

## License

MIT — free to use, modify and share.

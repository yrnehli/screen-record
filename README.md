# screen-record

A tiny, dependency-free web app for recording your screen in Chrome.

Uses [`getDisplayMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia) to capture a screen, window or tab, and [`MediaRecorder`](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) to save it. Recordings are MP4 where supported, otherwise WebM. Nothing leaves your machine.

## Run

The capture APIs need a secure context, so serve it from `localhost`:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Features

- Record a screen, window or tab (with tab/system audio if you allow it)
- Optional microphone, mixed into the same audio track
- Live preview, playback and one-click download
- Stops cleanly when you hit Chrome's "Stop sharing" button

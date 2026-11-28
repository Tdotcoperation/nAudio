# nAudio 0.2.0

Liquid-style web audio player. Native HTML5 audio first; FFmpeg.wasm fallback on unsupported codecs.

## Embed

```html
<script src="https://YOUR-DEPLOYMENT/naudio.js" defer></script>
<n-audio src="https://example.com/audio.mp3" theme="auto"></n-audio>
```

`theme`: auto / light / dark. `filename`, `background`, `volume` (0–1), `speed` (0.5–2), `repeat` are optional. Auto theme detects solid ancestor colors; for gradients/images set `background` manually. The expanded player needs visible overflow.

Run `npm install` and `npm run build`, then serve `dist` over HTTPS or localhost. Vercel installs the pinned FFmpeg packages and serves the decoder assets with CORS. Native playback is unchanged; fallback converts the first audio track to 320 kbps stereo MP3 locally. Fallback requires CORS on remote audio, WebAssembly and module/blob worker permissions, and is limited to 128 MiB and five minutes. DRM, corrupt files and unsupported codecs are excluded; iOS volume control may require device buttons. FFmpeg.wasm and its core are distributed under their respective licenses.

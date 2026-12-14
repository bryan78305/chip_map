# The chip map is moving west. The chokepoints aren't.

**Watch the film:** https://youtu.be/JDyfvLV6W2g

**Live page:** https://bryan78305.github.io/chip_map/


An interactive, narrated 3D film about the global semiconductor fab build-out (2026–2032), Terafab, and the eight supply gaps that follow. Produced by Bryan Cook.

## Files

| File | Destination path | Replace / NEW | What it is |
|---|---|---|---|
| `Chip_Map_Moving_West_captions.srt` | `chip-map/Chip_Map_Moving_West_captions.srt` | NEW | Caption file for YouTube and LinkedIn uploads |
| `Chip_Map_Thumbnail_1280x720.jpg` | `chip-map/Chip_Map_Thumbnail_1280x720.jpg` | NEW | 16:9 thumbnail for YouTube and LinkedIn |
| `audio/n00.mp3` | `chip-map/audio/n00.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n01.mp3` | `chip-map/audio/n01.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n02.mp3` | `chip-map/audio/n02.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n03.mp3` | `chip-map/audio/n03.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n04.mp3` | `chip-map/audio/n04.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n05.mp3` | `chip-map/audio/n05.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n06.mp3` | `chip-map/audio/n06.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n07.mp3` | `chip-map/audio/n07.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n08.mp3` | `chip-map/audio/n08.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n09.mp3` | `chip-map/audio/n09.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n10.mp3` | `chip-map/audio/n10.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n11.mp3` | `chip-map/audio/n11.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n12.mp3` | `chip-map/audio/n12.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n13.mp3` | `chip-map/audio/n13.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n14.mp3` | `chip-map/audio/n14.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n15.mp3` | `chip-map/audio/n15.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n16.mp3` | `chip-map/audio/n16.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n17.mp3` | `chip-map/audio/n17.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n18.mp3` | `chip-map/audio/n18.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n19.mp3` | `chip-map/audio/n19.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n20.mp3` | `chip-map/audio/n20.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n21.mp3` | `chip-map/audio/n21.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n22.mp3` | `chip-map/audio/n22.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n23.mp3` | `chip-map/audio/n23.mp3` | NEW | Narration clip (Kokoro TTS) |
| `audio/n24.mp3` | `chip-map/audio/n24.mp3` | NEW | Narration clip (Kokoro TTS) |
| `fonts/archivo-latin-400-normal.woff2` | `chip-map/fonts/archivo-latin-400-normal.woff2` | NEW | Archivo web font |
| `fonts/archivo-latin-600-normal.woff2` | `chip-map/fonts/archivo-latin-600-normal.woff2` | NEW | Archivo web font |
| `fonts/archivo-latin-800-normal.woff2` | `chip-map/fonts/archivo-latin-800-normal.woff2` | NEW | Archivo web font |
| `geo.json` | `chip-map/geo.json` | NEW | Coastlines and plate boundaries for the globe texture |
| `img/fab_build.jpg` | `chip-map/img/fab_build.jpg` | NEW | AI illustration (Grok), captioned as such |
| `img/fab_op.jpg` | `chip-map/img/fab_op.jpg` | NEW | AI illustration (Grok), captioned as such |
| `img/gas.jpg` | `chip-map/img/gas.jpg` | NEW | AI illustration (Grok), captioned as such |
| `img/infographic.jpg` | `chip-map/img/infographic.jpg` | NEW | Canva Gap Chase infographic |
| `img/packaging.jpg` | `chip-map/img/packaging.jpg` | NEW | AI illustration (Grok), captioned as such |
| `img/poly.jpg` | `chip-map/img/poly.jpg` | NEW | AI illustration (Grok), captioned as such |
| `img/power.jpg` | `chip-map/img/power.jpg` | NEW | AI illustration (Grok), captioned as such |
| `img/terafab_spacex.jpg` | `chip-map/img/terafab_spacex.jpg` | NEW | SpaceX rendering of Terafab |
| `img/titlecard.jpg` | `chip-map/img/titlecard.jpg` | NEW | Canva title card |
| `img/wafer.jpg` | `chip-map/img/wafer.jpg` | NEW | AI illustration (Grok), captioned as such |
| `index.html` | `chip-map/index.html` | NEW | The page: 3D globe film, timeline, dashboard, sources (YouTube embed slot at top: set YT_ID) |
| `three.min.js` | `chip-map/three.min.js` | NEW | three.js r128, bundled locally |
| `README.md` | `chip-map/README.md` | NEW | This file |

## What's in them
- **`index.html`** is the whole experience: a three.js globe with fab campuses, a 4D schedule, a live data panel, a capacity dashboard, and the sources list. It plays narration from `audio/` and images from `img/`.
- **Watch-the-film embed:** open `index.html`, `const YT_ID` is set to `JDyfvLV6W2g`, so the film appears at the top of the page. Change it or set it to `''` to hide the embed.
- **`#render`** at the end of the URL is a frame-stepping mode used to render the MP4. Visitors never need it.
- **The MP4 is not in this repo** (GitHub rejects files over 100 MB). It lives on YouTube and LinkedIn.

## Publish on GitHub Pages
1. Create a public repo named `chip-map` and upload the contents of this folder to its root.
2. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then **main** and **/(root)**, and save.
3. After a minute the site is at `https://<your-username>.github.io/chip-map/`.

## Verify locally
```
cd chip-map
python3 -m http.server 8000
# open http://localhost:8000 and press "Play the film"
```

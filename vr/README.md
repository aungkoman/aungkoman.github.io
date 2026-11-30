Let me check whether the authoring sources or any workflow docs exist in the repo, and confirm the export toolchain details.

## Short answer

There is **no source project and no build workflow in this folder**. `vr/` is the *compiled output* — the "APK". The authoring happened in a desktop program (3DVista Virtual Tour PRO) on someone's machine, and only the published build was copied here.

Evidence from git:

```
66a61fd  Aung Ko Man  2026-11-30 14:15  vr added
3,060 files changed, 50,392 insertions(+)
```

The whole folder arrived in **one commit today**, with no history before it. There is no `.vrtour` project file, no raw photos, no Publish settings, no build script, and no deploy workflow anywhere in the repo (`find` for `*.vrtour`/`*3dvista*` finds nothing). `.github/` only contains a leftover demo (`github-actions-demo.yml`), not a deployment.

## The Android analogy, mapped exactly

| Android | This project |
|---|---|
| Source code + `res/` | `.vrtour` project + raw 360 photos/video — **not in this repo** |
| Gradle build | 3DVista **Publish → "For Web / Mobile"** (GUI export, done elsewhere) |
| `build/outputs/…` | `index.html`, `script.js`, `lib/`, `media/`, `skin/`, `locale/`, `fonts/` |
| Signed APK | This `vr/` folder — a static site |
| `AndroidManifest.xml`, launcher icons | `manifest.json`, `favicon.ico`, `browserconfig.xml`, `misc/icon*.png` |
| R8/ProGuard obfuscation | `script_general.js` / `script_mobile.js` / `lib/tdvplayer.js` — minified, property names mangled to `Aj`, `Ns`, `_0x…` |
| ABI splits (`arm64-v8a`, `x86_64`) | `script_general.js` (desktop) vs `script_mobile.js` (mobile), plus `media/panorama_*/vr/quest3/` cubemaps for VR headsets |
| Release version string | `3DVista Player v:2045`, `Generated with v2024.0.15, Wed Sep 11 2024` (baked into `script.js`) |
| Play Store | GitHub Pages (this repo is `aungkoman.github.io`, a Jekyll site; `vr/` is just a subfolder) |

The version line `//Generated with v2024.0.15, Wed Sep 11 2024` is the timestamp of the export. That's the closest thing to a "build receipt" in the whole project.

## The original workflow, capture → deploy

This is the pipeline that produced what you have (the toolchain is 3DVista Virtual Tour PRO; nothing in the repo does any of these steps):

**1. Capture (on location in Myanmar)**
- 360° stills on a tripod: 360 camera (Insta360 / GoPro MAX / Ricoh Theta class) or DSLR + fisheye + pano head, usually bracketed exposures.
- Drone shots for aerial viewpoints — the scene I loaded, *"Awayyar View Point / Nay Pyi Taw"*, is an aerial panorama.
- 360° video for the "VR Room / Theater Room" screens, plus normal 360/YouTube videos.
- Narration recorded separately → the 13 `media/audio_*_en.mp3` files.

**2. Stitch & retouch (PTGui / Insta360 Studio / Photoshop)**
- Stitch into one equirectangular 2:1 JPEG per location.
- Nadir patch (remove the tripod), seam cleanup, colour/exposure balancing, often 8K+ output.

**3. Author in 3DVista Virtual Tour PRO**
- New project → import panoramas into the **Panoramas** library → 236 scenes.
- Hotspots per scene: *open panorama* (walk between scenes), *popup image* (the 978 `popup_*` images — photo galleries inside scenes), *popup video*, *text overlay*, *open URL* (the 15 embedded YouTube videos), *audio*, *change language*, *execute JavaScript*.
- **Floor plans / maps**: the "Country Map" + per-region maps (`map_*`) and the "Current Location Map" button — that's 3DVista's floor-plan/radar feature.
- **Skin** tab: the teal/gold buttons and bottom nav bar — those PNGs in `skin/` (`Button_*`, `IconButton_*` with `_rollover`/`_pressed` states) are the custom skin.
- **Language manager**: `locale/en.txt` + `locale/zh-SG.txt` (the UI offered English / မြန်မာစာ; Burmese strings live inside `en.txt`).
- **E-Learning module**: the quiz, score screen, CSV report (visible in `locale` as `quizScore_*`, `quizQuestion_*`).
- **Project settings**: title, description, social thumbnail, icons → generates `manifest.json`, OG/Twitter tags, `misc/icon*.png`.

**4. Publish (the "Gradle build" step)**
- Publish → **For Web / Mobile** → writes `index.html` + `script.js` + `script_general.js` + `script_mobile.js` + `lib/` + `media/` + `skin/` + `locale/` + `fonts/`.
- VR export → per-panorama cubemaps at `media/panorama_<GUID>_0/vr/quest3/{f,b,l,r,u,d}/0.jpg` (front, back, left, right, up, down) — 236 scenes × 6 faces, which is exactly what the WebXR player in `lib/tdvplayer.js` uploads as a cube map.
- Asset pipeline inside the export: `lib/basis/basis_transcoder.js` (Basis/`.ktx2` textures), `lib/draco/` (mesh compression), `lib/Hls.js` (adaptive 360 video), `lib/WebVRPolyfill.js` / `lib/webxr-polyfill.js` + `lib/webxr-input-profiles/` (controllers).

**5. Deploy**
- Copy that output folder into a web host. Here it was dropped into this GitHub Pages repo as `vr/`, committed, and GitHub Pages serves `https://aungkoman.github.io/vr/` (no build step, no Actions needed — Pages serves static files straight from the branch).
- The metadata in `index.html` points at a former dedicated domain, `https://www.myanmarvrtour.com/`, which **now returns 404** — the original deployment is gone, which is why this folder is the only surviving copy.

## Why your copy is incomplete

The folder is not the whole export. `locale/en.txt` references **1,440 media files; 435 don't exist here**:

- every full-size map image (`map_*_en_0.jpg` … `_3.jpg`) — only `_t.jpg` thumbnails exist;
- the intro videos `video_*_en.mp4` and their posters;
- a narration MP3 and several album photos;
- **44 of the 236 panoramas lack cube faces** (31 scenes miss one face, 9 miss two, a few have only 1–3). The first scene, `panorama_82C12434…`, is missing `l` and `d` — that is exactly why the tour hangs on "Loading… Please wait".

`git ls-files` confirms those files were **never committed**; only 2,932 media files are tracked (mostly thumbnails). So the copy that was imported into this repo was already partial — nothing was lost by git here.

## If you want to recreate or rebuild it

1. **Faithful route:** get the `.vrtour` project + raw panoramas, open in 3DVista Virtual Tour PRO (paid, Windows/Mac), adjust, then Publish → For Web / Mobile again → replace `vr/` contents. This is the only way to regenerate the minified `script_general.js` correctly.
2. **Free route:** keep the existing 192 complete panoramas and build your own tour with Marzipano, Pannellum or A-Frame + a small JS router; you'd lose the 3DVista skin, quiz and VR cubemap streaming (you can feed equirectangular JPEGs directly, though — you'd need the originals, since the export only ships cube faces).
3. **Patch this build only:** I can generate placeholder faces for the 44 incomplete scenes so at least the VR Room loads — a cosmetic fix, not a rebuild.

I checked git history, tracked vs. missing files, the authoring-tool strings inside the build, and ran the tour in the browser earlier; I could not see the original project file or raw capture, so steps 1–4 above are reconstructed from the artifacts (file names, `locale` keys, skin assets, player internals) rather than from any documentation in the repo.
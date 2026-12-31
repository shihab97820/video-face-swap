# VideoSwap

Swap a face in any video, right in your browser. Your photo and video stay on
your device - nothing is uploaded to a server.

## How to use

1. Upload a clear, front-facing **source photo** showing the full head.
   **Full Head (Beta)** is the default mode: hair, ears and head shape come
   from the source photo, down to the neck. **Face Only** swaps only the
   inner face and keeps the target hair and head shape.
2. Upload a **target video** (MP4, MOV or WEBM). Short clips of 5-15 seconds
   work best, especially on integrated graphics.
3. Adjust **Trim** if you only want part of the video.
4. Use **Adjust Head** to place the head professionally: drag the head
   directly on the preview, or use **Head Size** (60-130%, Auto Fit
   default 92% so the head fits the neck and body), **Position X/Y**,
   **Rotation**, **Neck Coverage** (how far down the neck the head
   covers) and **Edge Feather**. **Auto Fit** resets everything to the
   professional auto size and position; **Center** only recenters.
5. Tap **Preview 3 sec + Speed Check** to see the result and how fast your
   device can process it.
6. Tap **Export** and keep the tab open and visible. Export records in real
   time, so a 10 second clip takes at least 10 seconds.
7. Download the result. It is MP4 when your browser supports recording MP4,
   otherwise WEBM (the button always shows the real format).

## Defaults for integrated graphics

- Resolution: **720p** (1080p and Original are available but slower)
- Quality: **Fast**
- Enhance and HD 2x: off
- Anti-Flicker, Face Tracking, Skin Match, Lighting and Keep Audio: on

## What works

- Source photo upload, drag and drop, and paste (Ctrl+V)
- Target video upload and drag and drop
- Full Head mode (Beta): source head cut out with MediaPipe selfie
  segmentation, aligned to the target head by face landmarks, target head
  covered, neck join feathered, inner-face warp on top for expression
- Face detection and landmarks with MediaPipe Face Landmarker
  (GPU delegate with automatic CPU fallback)
- Real-time face warp onto video frames with WebGL
- Selected face (tap a face in the preview) or all faces
- Trim start/end, 3 second preview with speed estimate
- Adjust Head controls: drag the head on the preview, head size,
  position X/Y, rotation, neck coverage and edge feather, with an
  Auto Fit reset (settings are remembered in your browser)
- Blend control
- Skin tone and lighting matching
- Crop to Original, 9:16, 16:9 or 1:1
- Keep or mute the original audio in the export
- Progress bar, cancel export, before/after (Show Original) toggle
- Saved face stored only in your browser (localStorage)
- Dark mode

Options marked **Soon** in the interface are not implemented yet.

## Limits

- Side-facing, covered, very small or dark faces swap poorly and may flicker.
- Full Head is Beta: on busy backgrounds the covered target-head area can
  show as a soft patch, and the neck join may be visible. A plain
  background and a source photo with the full head visible work best.
- Export is real-time recording; if processing is slower than real time,
  some frames are dropped. The speed check warns you before you export.
- A clear front-facing source photo gives the best result.

## Run locally

Open `index.html` through any static file server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`. The face model loads from a CDN, so an
internet connection is needed on first load.

## GitHub Pages

Settings -> Pages -> Build and deployment -> Deploy from a branch ->
Branch: `main`, folder: `/ (root)` -> Save. The site will be published at
`https://shihab97820.github.io/video-face-swap/`.

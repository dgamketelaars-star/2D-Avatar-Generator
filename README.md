# 2D Avatar Video Generator

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dgamketelaars-star/2D-Avatar-Generator/blob/main/ditisweety_avatar_generator.ipynb)

Turns a recorded talking-head video into the same video performed by a 2D character. Upload one
PNG of the character and a source video; the notebook tracks the person's face frame by frame and
renders the character copying their blinks, mouth shapes, eyebrows and head movement, with the
original audio on top. No rigging, no per-character training.

It builds on [POC 2](https://github.com/dgamketelaars-star/POC-2----Face-movement-2D-THA4-MediaPipe-),
which proved the face-to-character pipeline on a short clip, and makes it usable for real
15–30 minute YouTube-style recordings.

## What it adds over the proof of concept

- **Long-video support.** Output is rendered in ~60-second chunks, each written to its own file,
  so a hiccup late in a long run doesn't corrupt one huge file. Progress is reported across the
  whole video: `Rendering chunk 3/18 -- frame 4200/27000`.
- **Continuous tracking.** MediaPipe runs in `VIDEO` mode with timestamps that keep counting
  across chunk boundaries, so chunking only affects how output is written, never tracking quality.
- **Smoothing that keeps expressions crisp.** Head movement and eyebrows are smoothed with an exponential
  moving average to remove jitter, while blinks and mouth shapes are left unsmoothed so speech and
  blinking stay instant.
- **Original audio.** The rendered chunks are joined with FFmpeg (stream copy, no re-encode) and
  the source video's audio is muxed back in as AAC.
- **Video by URL.** Long recordings can be fetched server-side with `yt-dlp` instead of uploaded
  through the browser; direct upload remains as a fallback for short clips.
- **Safe image handling.** A character PNG that isn't 512×512 RGBA is letterboxed onto a
  transparent 512×512 canvas instead of stretched, with a clear warning.
- **Chroma-key output.** Green background (for compositing in a video editor) or white.

## Pipeline

```
Source video (upload or URL via yt-dlp)
   │  per frame, continuous timestamps
   ▼
MediaPipe Face Landmarker (VIDEO mode) ──▶ blendshapes + head transform
   │
   ▼
THA4 MediaPoseFacePoseConverter00 ──▶ 45-dim pose ──▶ EMA smoothing (not on eyes/mouth)
   │
   ▼
THA4 poser + 512×512 character PNG ──▶ frame on green/white background
   │
   ▼
~60 s chunk files ──▶ FFmpeg concat ──▶ mux original audio ──▶ final MP4
```

## Running it

1. Open the notebook in Colab with the button above and select a **GPU runtime** (a T4 is enough).
2. Run the setup cells (1–7): they clone THA4, install dependencies and load the models once.
3. **Cell 8** opens a file picker for the character PNG (ideally 512×512 RGBA).
4. **Cell 9**: paste a video URL in `VIDEO_URL`, or leave it empty to upload a short clip.
5. **Cell 10** generates the video; set `BACKGROUND` (`"green"` or `"white"`) and `CHUNK_SECONDS`.
6. **Cell 11** previews the result and downloads the MP4.

To process another video, re-run cells 8–11; the models stay loaded.

**Runtime:** this uses THA4's full zero-shot "teacher" model, so rendering is slower than real
time. A 15–30 minute recording can take well over an hour on a T4.

Only use videos and character images you have the rights to.

## Tech stack

Python · Google Colab (GPU) · PyTorch · MediaPipe Face Landmarker · OpenCV · FFmpeg ·
imageio · yt-dlp · Talking Head(?) Anime 4 (THA4)

## Credits

- **Talking Head(?) Anime 4** by Pramook Khungurn:
  [talking-head-anime-4-demo](https://github.com/pkhungurn/talking-head-anime-4-demo). The code
  and model checkpoints are downloaded at runtime and are not redistributed here; see that
  repository for their license terms.
- **MediaPipe Face Landmarker** by Google: model downloaded at runtime from Google's model storage.

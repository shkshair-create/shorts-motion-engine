# Shorts Motion Engine

An independent, offline-first cinematic typography editor for vertical Shorts. No maps, no audio, no AI, no build step, no runtime dependencies. Dark near-black visuals, red accents, and system-font Roman Urdu/English, Hindi, Urdu and Arabic text. Fresh projects, placeholders and all four template examples default to Latin-script Roman Urdu.

**Version:** v0.1.0

**Live app:** https://shkshair-create.github.io/shorts-motion-engine/

## Create a Short

1. Start in Roman Urdu / English (Latin), or choose Hindi, Urdu or Arabic localized samples; then choose Facts/countdown, Quote/Ayat, Timeline/story, or Hook + reveal.
2. Paste a script, one nonempty line per scene, and split. Splitting and loading examples replace current scenes after confirmation.
3. Edit text and seconds, choose project language/direction or per-scene AUTO/RTL/LTR, reorder, add or delete scenes. Splitting detects Devanagari, Arabic script or Latin. Urdu and Arabic share a Unicode range, so select Arabic explicitly when needed. Latin text is left-to-right by default. Reading-time estimates use both whitespace-delimited words and character counts.
4. Preview or scrub the integer-frame 30 fps timeline.
5. Export at 1080×1920 or 720×1280. Save JSON before closing.

Examples are original placeholder writing, not Quranic quotations. Proofread sacred text and attribution before publishing. Quote mode leaves the text stationary and uses only a gentle opacity transition.

## Export and portability

- H.264 MP4 uses browser WebCodecs and a small inline ISO BMFF muxer. No CDN, external muxer or server encoding.
- If H.264 support is unavailable, the editor records a WebM fallback in real time. The extension remains .webm; it is never disguised as MP4. Keep the tab visible during fallback recording.
- Progress and cancellation are available. A persistent download link allows another download of the most recently generated file.
- MP4 rendering advances exactly one integer 30 fps frame at a time; no wall-clock animation randomness. WebM recording timing depends on browser scheduling.
- Project JSON contains all editable scenes, durations, directions, project language/direction, template, engine identifier and schema version. Imports validate before replacing the project.
- Up to 100 scenes, 600 characters per scene, 1–60 seconds per scene. Very long exports use substantial memory; start with a short test.

## Run locally / offline

Open index.html directly, or serve this repository as static files. The entire application is inline. Once loaded it needs no network access; save index.html locally to reopen without a connection. No service-worker installation or later offline-navigation cache is implied. GitHub Pages publishes main at the repository root.

System fonts only: glyph coverage and exact typography vary by operating system. Arabic/Urdu lines are shaped as complete strings rather than reversed character arrays. Select RTL explicitly for mixed passages when needed. There are no external assets, analytics, paid services, uploads or accounts in the app.

## v0.1.0 verification

Browser checks on December 1, 2026: paste/split; text and duration edits; RTL selection; reordering; add/delete; advancing preview; JSON save/load through the actual file handler; and no external resource requests on live load. Downloaded 1080×1920 H.264 MP4s were inspected end to end, including Roman Urdu after the language update and rechecked Hindi/Urdu-script scenes. The earlier Arabic smoke sample was also readable and connected. Animation was visible with no observed blank frames or clipping.

The 390 px live viewport passed with no horizontal overflow, working edit/reorder/add/delete and preview controls, and 44×44 px minimum buttons. Latin defaults for all four templates, script auto-detection, language/direction JSON roundtrip, cancellation and a downloaded playable 720×1280 WebM fallback were checked. The 720×1280 H.264 route was also exercised. The browser canvas screenshot limitation was worked around by inspecting exported video, not by claiming a black screenshot proves a failure.

Owner-device checks still matter: installed fonts, hardware/browser codec availability, long projects and mobile export performance. No AAC, audible TTS, AI-provider or screen-reader audits were attempted. Those features are outside this slice; all exports are silent.

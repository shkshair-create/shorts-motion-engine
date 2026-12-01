# Shorts Motion Engine

An independent, offline-first cinematic typography editor for vertical Shorts. No maps, no AI, no build step, no runtime dependencies. Dark near-black visuals, red accents, and system-font Roman Urdu/English, Hindi, Urdu and Arabic text. Fresh projects, placeholders and all eight template examples default to Latin-script Roman Urdu.

**Version:** v0.3.0

**Live app:** https://shkshair-create.github.io/shorts-motion-engine/

## Create a Short

1. Start in Roman Urdu / English (Latin), or choose Hindi, Urdu or Arabic localized samples; then choose Facts/countdown, Quote/Ayat, Timeline/story, Hook + reveal, Top-10, Quiz, Day in history, or Short moral story.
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

## v0.2.0 — local audio and narration

Import local MP3/WAV narration and optional looping music. The SVG waveform shows narration energy; drag numbered boundaries (or arrow keys) to move adjacent scene boundaries by frame-accurate increments. The last-scene fit action aligns to narration end, within the 1–60 second scene limits. Narration starts at zero in the editor; an enabled export intro shifts it after the intro. Music automatically ducks smoothly when narration energy is present and recovers in gaps; volumes and duck depth are adjustable. This is energy detection, not speech recognition.

Audio files stay in memory. Project JSON stores file descriptors and volume/duck settings, **not audio bytes**. Re-import files after loading JSON or reloading the page. Export refuses unresolved audio references rather than silently dropping them. Remove a reference to export without that track. Imports are limited to 100 MB / 10 minutes per track, and audio exports to 10 minutes.

Auto export includes AAC audio in H.264 MP4 when the browser supports AAC encoding. If AAC is unavailable with attached audio, Auto chooses audio-preserving Opus WebM. Explicit WebM compatibility mode is also available. It records in real time: keep the tab visible. No-audio MP4 works independently of AAC support.

### Verification — December 1, 2026

Live editor tests passed: JSON file-handler roundtrip, audio-reference restoration and missing-file guard, add/delete/reorder, script auto-detection, all 16 original template/language combinations, keyboard boundaries, actual pointer dragging, last-scene fit, and invalid-volume rejection. A 390 px iframe had no horizontal overflow, no buttons below 44×44 px, and no external resource requests.

A generated 3-second narration WAV with a 1-second gap and a music WAV decoded correctly. Waveform data had 200 active and 100 silent 10 ms windows. With voice muted, music RMS recovered from 0.01085 during narration to 0.04100 in the gap.

Downloaded 1080×1920 H.264 MP4 and audio-preserving VP9/Opus WebM were inspected visually end to end: readable two-scene Roman Urdu text, no observed blank frames. MP4 track duration was exactly 3 seconds. WebM contained a 1080×1920 video track plus a two-channel Opus audio track, with final packet timestamps near 3 seconds (real-time recorder timing is browser-dependent). The 720×1280 MP4 route was also exercised.

This test browser reports AAC encoding unavailable, so actual AAC-in-MP4 encoding remains a supported-device check. **No audible checks were attempted**: audibility, mix quality, installed fonts, long-project performance, and hardware/browser differences must be checked on the publishing device.

## v0.3.0 — premium visuals

- Choose fade, slide, zoom-blur, wipe or none as the project transition; each scene can override its entrance. Transitions overlap within existing scene timing, so they do not extend the project. Quote/Ayat remains stationary with a gentle fade.
- Four new templates: a ten-scene ranked countdown, quiz question → think beat → answer, day-in-history prompts, and a short moral story. All eight templates default to Roman Urdu/English Latin content, with selectable Hindi/Urdu/Arabic samples. History prompts are placeholders: supply verified dates, facts and sources.
- Quiz examples use question || answer lines when split; the answer also has its own scene editor. The question occupies the opening 45% of a scene, the think beat runs through 62%, then the answer is revealed.
- Apply the built-in Studio dark/red look in one click. Edit background/accent/text colors, name and save up to 20 custom presets, and apply them later. The current brand and saved presets travel in project JSON.
- Toggle branded intro/outro independently, with a shared duration of 1–4 seconds (default 2), title, tagline and outro text. These are added only at export; editable scene timings stay unchanged. Narration starts after the intro, music covers the complete export, and the displayed export length includes framing.
- JSON imports migrate v0.1.0 and v0.2.0 projects and preserve v0.3.0 transitions, answers, brand presets and framing settings. Audio remains reference-only.

### v0.3.0 verification — December 1, 2026

All 32 template/language combinations rendered and validated. A project file roundtrip preserved a custom color preset, per-scene transition, edited quiz answer and stinger settings; old-version migrations and invalid-setting rejection passed. Editor text/duration edits, add/delete/reorder, play/pause/restart/scrub and export cancellation passed. The 390 px layout had no horizontal overflow or undersized buttons, and live load made no external resource requests.

A downloaded 1080×1920 H.264 MP4 (11.5 seconds) was inspected visually end to end: two-second intro/outro, five readable scenes exercising all four transition types, dark/red branding and no observed blank frames or clipping. A downloaded 720×1280 five-second quiz MP4 showed question → SOCHIYE think cue → answer, with no observed clipping or blank frames.

A downloaded seven-second 1080×1920 WebM contained video plus a two-channel Opus audio track, with final packet timestamps near seven seconds. Its intro, two text scenes and outro were visually inspected. Separate waveform/mix measurements confirmed the narration's two-second intro offset and its silent gap/outro. The browser still reports AAC encoding unavailable: actual AAC-in-MP4 and all audible quality checks remain publishing-device checks, not claims of this verification.

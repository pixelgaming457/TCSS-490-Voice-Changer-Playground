# CLAUDE.md

This file guides Claude Code when working in this repository. The first half is a log of how the project was planned and changed. The second half is the technical reference.

# Project log

## What I set out to build (2026-12-13)

This is my second extra artifact. I wanted something just for fun: a recorder, like when people record their voices just to listen back, but with a twist.

## What I asked for, in order

1. **Ideas within my interests.** The agent suggested theatre tools (an audition monologue timer, a character workbook) and music tools (ear training, a violin fingerboard trainer, a practice tracker). It mentioned that anything using the microphone only works on a live website, not inside the Claude viewer.
2. **A recorder with a twist.** The agent offered four twists: a voice changer playground, a reverse speech challenge, a scene partner made of my own voice, and a daily voice time capsule.
3. **I picked the voice changer playground.**

## Decisions

Mine:
- A voice recorder that's just for fun, built as a voice changer playground.

Made by the agent, which I kept:
- **Ten effects** (normal, chipmunk, villain, robot, phone call, cathedral, echo, slow motion, alien, underwater), plus a **Backwards** switch that works with any of them. All the effects are built in the browser, with no audio files.
- **Clicking an effect replays the clip right away**, so it's quick to flip through voices.
- **Other ways to load a clip**: an uploaded audio file or a built-in sample tune. The Claude viewer blocks the microphone, so these let the page be tried there too.
- **"Save as a file" saves exactly what you just heard.** The page records its own output while it plays, so the file includes the effect. It saves as WebM (or M4A in Safari), because those formats work both on a normal website and in the Claude viewer.
- **Kept takes are stored in the browser** (IndexedDB), with rename, load and a two-click delete.
- **Quiet recordings are evened out** to a consistent loudness, so effects like robot and phone call stay audible.
- A bright yellow page, a big pink record button and a waveform that fills in pink as the clip plays.

## What changed as it was built

1. **Tested in a browser with a simulated microphone**, covering recording, all ten effects, backwards, saving a file, keeping, renaming, reloading, loading and deleting takes, and the sample tune. There were no errors. It was checked at desktop width and phone width, in light and dark themes.
2. Published as a Claude artifact, with permission to save files in the viewer, then packaged for its own GitHub repo.

# Technical reference

- Everything is in `index.html`: HTML, CSS and one script, with no build step or library. The only outside resource is the Rubik font, from Google Fonts.
- A clip is `{name, sr, data}`, where `data` holds the clip's mono samples as a `Float32Array`. `toClip` mixes a decoded recording down to mono and evens out quiet recordings.
- `build(ac, kind, src, out, extras)` wires one effect between the source and the output. It returns `{rate, tail}`: the playback speed, and how long the sound rings on after the clip ends. Oscillators that drive an effect go in `extras` so they start and stop with the clip.
- `play()` also sends the output to a `MediaStreamDestination` recorded by `MediaRecorder`. That recording becomes the "Save as a file" download. Inside Claude it's saved through the `downloads` capability; elsewhere, through an ordinary download link.
- Kept takes live in IndexedDB: database `voice-playground`, store `takes`, records `{id, name, fx, rev, sr, data, created}`. Keep these names, or convert the old data, if the format changes.

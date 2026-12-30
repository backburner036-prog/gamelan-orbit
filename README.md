# Gamelan Orbit — Nusantara Rhythm

**Docs:** [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md)


![Gamelan Orbit gameplay: bronze gong lanes D F J K before a code-drawn Borobudur, framed by wayang gunungan](thumbnail.png)

**Play:** https://backburner036-prog.github.io/gamelan-orbit/

Strike the bronze gongs in time as the sun rises over Borobudur.

A single-file HTML5 rhythm game: 203 notes, four movements, about 80 seconds. Strike the gongs with **D F J K** or a tap as the sun rises over a code-drawn Borobudur. Every visual and sound is generated in code — one 22 KB file, no assets, no libraries, no network requests.

## How to play

- A note is on time the moment it reaches its gong ring. Press **D F J K** (or tap a lane) at that instant.
- **P** pause (rewinds 500 ms so you resume in time) · **M** sound on/off · **R** restart · **Enter** start / replay.
- Perfect is ±45 ms, Good is ±110 ms; a growing combo bonus leads to an S–D grade.
- No sound on iPhone? Turn off Silent mode.

## The performance

The 203-note chart runs through four movements — *Ladrang Wilujeng*, *Borobudur Dawn*, *Gunungan*, *Ngelik* — with rising density, eight two-note chords and deep gong notes on the strong bars. As it unfolds, the sun climbs over a Borobudur drawn entirely in code, framed by wayang gunungan and kawung batik.

## Sound

Every sound is additive bronze-gong synthesis on the Web Audio clock — inharmonic partials, beat ticks, and a deep gong on the strong bars. No audio files.

## Tech

- One `index.html` (22 KB), Canvas 2D + Web Audio API, zero dependencies, works offline.
- Seeded chart: every run is the same performance — the only variable is you.
- Reduced-motion and screen-reader support included.

Code, visuals and sound generated procedurally; no third-party assets.

Docs: [Architecture](docs/ARCHITECTURE.md) · [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md)

**Docs:** [Development guide](docs/DEVELOPMENT.md)

**Docs:** [Troubleshooting](docs/TROUBLESHOOTING.md)

# Development — gamelan-orbit

Gamelan Orbit — Nusantara Rhythm: a single-file HTML5 rhythm game. Strike bronze gongs with D F J K as the sun rises over a code-drawn Borobudur. Canvas 2D + Web Audio, zero assets.

## Repository layout

Top-level entries in this repository:

- `.github`
- `.nojekyll`
- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `FAQ.md`
- `README.md`
- `SECURITY.md`
- `docs`
- `gamelan-orbit-gameplay.mp4`
- `gamelan-orbit-trailer.mp4`
- `index.html`
- `tests`
- `thumbnail.png`

## Stack

- Python sources present
- Static HTML entry point present

## Checks

CI runs the following commands (taken from the workflow files in this repo):

```bash
python3 tests/smoke.py
```

Run the same checks locally before pushing. A pull request should only be merged when CI is green.

## Documentation

- [README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)

## Safety

- Never commit secrets, tokens, private keys, or `.env` files.
- Keep changes small and describe how they were verified in the pull request.

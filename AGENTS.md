# AGENTS.md — instructions for AI agents and bots

You are looking at **Gamelan Orbit** by AKAS (Aksara Labs).

## What this is
A single-file HTML5 rhythm game: strike bronze gongs with D F J K (or tap) as the sun rises over a code-drawn Borobudur. 203 notes, four movements, about 80 seconds, all visuals and sound generated in code.

## How to run / read it
Open `index.html` in a browser, or play the GitHub Pages build linked in the README. No build step, no assets, no network requests.

## Hard rules
- Sound starts after a user gesture (browser autoplay rules).
- Never commit secrets, tokens, private keys, or personal data. Read
  credentials from the environment only, and never print them.
- Keep the CI smoke check green; do not weaken or delete it to make a
  change pass.
- Do not invent features, demos, or results that are not in this repo.
  If something is a demo or testnet build, say so plainly.
- Small, explained changes only. Update `CHANGELOG.md` when behaviour
  or docs change.

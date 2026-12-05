# Speegle

A speed-Wordle: one word at a time, four to eleven letters, against the clock.

Single-file game — everything (dictionary, styles, logic) lives in `index.html`. No build step, no dependencies, no network requests.

## Play

Open `index.html` in any browser, or visit the GitHub Pages link for this repo.

## Features

- **Run modes:** Random, Daily, or a shared Seed code (e.g. `KQ7M2X-5`).
- **Word lengths:** 4 to 11 letters. **Difficulties:** Easy (7 guesses, 10s miss penalty), Normal (6 / 20s), Hard (5 / 30s, hints required).
- **Run lengths:** 5, 10, 25 words, or Endless.
- **Practice mode:** endless and untimed, no miss penalties, nothing saved. Toggle it from the Run card or the settings drawer.
- **Daily streak:** one credit per calendar day, shown as a header chip and a 14-day calendar in Stats.
- **Optional stopwatch and penalties:** both can be switched off in settings; untimed runs are unranked and never saved.
- **Stats:** personal-best times and per-word ghosts, history, and an SVG time chart, all stored in `localStorage`.

## Storage keys

`spegle-settings`, `spegle-history`, `spegle-run-*`, `spegle-streak`.

All writes are wrapped in try/catch, so the game still plays when storage is blocked (private browsing, sandboxed previews) — it just will not remember anything.

## Known issue

`runKey()` does not include the seed code, so a seeded run shares its personal best and ghost with a random run of the same length and difficulty.

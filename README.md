# Error404404 Radio Stream

A real, wall-clock-synced 24/7 internet radio station. Everyone who tunes in hears the same track at the same moment — no pause, no skip, no rewind.

## How it works

The broadcast runs on a deterministic daily shuffle seeded by the current date. Every listener's browser independently computes the same track order and the same playback position, so the station stays in sync across devices without a server.

The only control is **Tune In / Mute**.

## Files

| File | Purpose |
|---|---|
| `Radio.html` | Styled version — full site design |
| `Radio-plain.html` | Plain version — no CSS, just the radio player |
| `radio-tracks.js` | Track manifest (durations + file paths) — primary source of truth |
| `build-radio.ps1` | PowerShell script to regenerate `radio-tracks.js` from local audio files |
| `RefreshRadio.exe` | Windows GUI wrapper for `build-radio.ps1` |
| `style.css` | Shared stylesheet (styled version only) |
| `main.js` | Shared JavaScript — clock, boot screen, terminal, Konami easter egg |
| `BG.jpg` | Background image |
| `rain.gif` | Rain overlay effect |

## Deploying

1. Put your audio files in a `Songs/` folder and (optionally) short ident clips in a `DJI/` folder in the same repo.
2. Run `build-radio.ps1` (or `RefreshRadio.exe`) to generate/update `radio-tracks.js` with accurate durations.
3. Deploy the folder contents to GitHub Pages (or any static host).

The radio reads tracks from `radio-tracks.js` first. If no manifest is found, it falls back to the GitHub API to discover audio files — update the `REPO` constant in `Radio.html` if you use that path.

## Versions

- **Styled (`Radio.html`)** — requires `style.css`, `main.js`, `BG.jpg`, `rain.gif`, `radio-tracks.js`
- **Plain (`Radio-plain.html`)** — requires `radio-tracks.js` only; everything else is self-contained

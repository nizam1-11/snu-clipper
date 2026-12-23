# SNU Clipper

Offline Windows app that turns long videos into short, ready-to-post clips. Nothing is uploaded — transcription, clip selection, editing and rendering all run on your computer.

## Download

- **Installer:** [SNU-Clipper-Setup-v1.23.3.exe](https://github.com/nizam1-11/snu-clipper/releases/latest/download/SNU-Clipper-Setup-v1.23.3.exe)
- **Portable ZIP (fallback):** [SNU-Clipper-v1.23.3-win-x64.zip](https://github.com/nizam1-11/snu-clipper/releases/latest/download/SNU-Clipper-v1.23.3-win-x64.zip)

All releases: https://github.com/nizam1-11/snu-clipper/releases

## What it does

- Finds hook-and-payoff moments from the transcript, audio energy and laughter signals; optional AI scoring with a free OpenRouter key
- **Force this exact moment** — pin a time range that always becomes a clip
- Dynamic captions: 26+ styles, editable wording, word-level animation, Urdu/Hindi/Arabic/Devanagari support
- **Look & effects** — color grading, zoom/crop, face follow, rotate, mirror, speed, Desi mode
- **Media library** — your own B-roll and music folders, matched offline and applied automatically as new clips are made; also re-apply to finished clips
- Filler-word removal, silence tightening, memes on punchlines, text cards and logo
- **Auto-clean** — when a project finishes, only the finished `clip-*.mp4` videos and `project.json` remain; thumbnails, subtitles, transcript and analysis files are removed
- Built-in updater via `latest.yml`, project backup/import (`.snuproject`), batch queue, storage dashboard

## Requirements

- Windows 10/11 (x64)
- No internet needed after install (local Whisper models are downloaded once on first use)

## Development

```bash
npm install
npm run build
npm run verify
npm run verify:source
```

`npm run build` packs `out/` into `resources/app.asar`; native binaries stay in `resources/app.asar.unpacked`.

## License

See [LICENSE](LICENSE).

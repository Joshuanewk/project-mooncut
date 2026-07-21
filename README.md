# MoonCut

AI-powered professional video editing — desktop-first, local-first, beginner-friendly.

## Monorepo

| Package | Description |
|---------|-------------|
| `apps/desktop` | Electron editor (primary product) |
| `apps/web` | Marketing site, pricing, downloads |
| `apps/api` | Licensing, Stripe, auth API |
| `packages/core` | Timeline engine, project state, autosave |
| `packages/ui` | Shared React UI primitives |
| `packages/licensing` | Free / Pro tier gates |
| `packages/ai` | Modular AI editing pipeline |
| `packages/ffmpeg` | FFmpeg export & media processing |

## Requirements

- Node.js 20+
- FFmpeg on PATH (desktop)
- Windows / macOS / Linux

## Quick start

```bash
npm install
npm run dev:desktop   # Editor
npm run dev:web       # Website (port 3000)
npm run dev:api       # API (port 4000)
```

## Build desktop installers

```bash
npm run build:desktop
```

Produces `.exe` (Windows), `.dmg` (macOS), and AppImage (Linux) via electron-builder.

## License tiers

- **Free**: Timeline editing, waveforms, snap, basic export, autosave
- **Pro**: AI edits, GPU acceleration, 4K/8K, advanced grading, pro codecs

Set `MOONCUT_LICENSE_KEY` or activate via Account in-app.

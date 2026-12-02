---
sidebar_position: 3
title: Plugins
---

# Plugin Development

Plugins extend BeatBax with additional sound chip backends, export targets, and integration points. Start here when a feature should be usable across the CLI, web app, and desktop app instead of living in one UI.

## Common Plugin Areas

- **Sound chip backends** — e.g. `@beatbax/plugin-chip-sms`, `@beatbax/plugin-chip-spectrum-128`
- **Export targets** — e.g. `@beatbax/plugin-exporter-vgm`, `@beatbax/plugin-exporter-arkos`, `@beatbax/plugin-exporter-famitracker`
- **Import sources** — resolve shared instruments or song assets from new locations
- **Tool integrations** — expose engine functionality to external workflows

## Registration

Register chip plugins and exporter plugins **explicitly** with the engine/host registries. Chip plugins may declare related exporters via `exporterPlugins`, or the host/CLI may import and register exporter packages at startup. Do not rely on async chip-exporter auto-resolution.

Exporters should prefer **payload-first** returns (`ExportPayload` / bytes / string) when `outputPath` is omitted so desktop and browser hosts can download results.

Optional chip hooks: `configureForSong(ChipSongContext)`, `validateSong()`, `getMeterDisplayGain()`, `preloadForPCM(insts, options?)`, wizard metadata (`NewSongWizardMetadata`, `status`).

Implement `preloadForPCM` when the chip loads samples asynchronously (for example NES DMC). Load failures should not throw: report each one through the optional `options.onWarn({ component, message })` callback (types `ChipPreloadOptions` and `ChipWarning`), and fall back to `console.warn` when no callback is passed. The engine `Player` exposes the same warnings as `player.onWarn`, and Desktop shows them in the Output panel.

## Development Flow

```powershell
npm run engine:build
npm run cli:build
npm test
```

For new chip support, validate both rendered audio behavior and exporter behavior where applicable. For new export targets, include small `.bax` fixtures that cover timing, instruments, metadata, and edge cases.

Useful upstream guides:

- [SMS plugin README](https://github.com/kadraman/beatbax/blob/main/packages/plugins/chip-sms/README.md)
- [Spectrum plugin README](https://github.com/kadraman/beatbax/blob/main/packages/plugins/chip-spectrum-128/README.md)
- [Creating plugins](https://github.com/kadraman/beatbax/blob/main/docs/contributing/creating-plugins.md) — includes Desktop **Instrument Editor** schema fields (`previewMode`, `previewOctave`, optional `bundledSampleMeta`)
- [Chip plugin starter template](https://github.com/kadraman/beatbax-plugin-chip-template)

Chip `instrumentEditor` schemas may set per-type preview behaviour for Desktop: melodic piano octave, oneshot **Trigger** (noise/DMC), or Game Boy noise `uge_note` strip. Hosts also treat Spectrum/AY `tone_mix=true` as oneshot preview. See [Instrument Editor](/docs/tools/instrument-editor).

## Installing into BeatBax Desktop

[BeatBax Desktop](/docs/tools/desktop) can install a standalone chip package at runtime without rebuilding the app. In **Settings → Plugins → User plugins**, choose **Install** and pick a packed `.zip` or `.tgz` of the built package. The app reloads afterward.

- Pack with `npm pack` (or the template’s `npm run pack:desktop`) so `dist/` and `package.json` are in the archive. Do not install a source-checkout zip.
- Package names must match `@beatbax/plugin-chip-*` or `beatbax-plugin-chip-*`.
- Desktop and CLI installs are separate: a Desktop install does not appear in the CLI, and a CLI `node_modules` / `npm link` install does not appear in Desktop.
- Web-lite does not install user plugins.
- Installing a package is the same trust decision as `npm install` for the CLI. Install-time shape checks and later plugin execution both run in the sandboxed Desktop renderer (no Node integration) and share the host `@beatbax/engine` instance.

Authors should implement **both** `render()` (CLI / export PCM) and `createPlaybackNodes()` (Desktop live Web Audio) for every voice that must sound correct in Desktop. See [Creating plugins](https://github.com/kadraman/beatbax/blob/main/docs/contributing/creating-plugins.md) and the template README.

Standalone exporter package install in Desktop is not available yet (tracked separately).

## Related Docs

- [Sound Chip Plugins](/docs/chips/overview)
- [Settings → User chip plugins](/docs/tools/settings#user-chip-plugins)
- [Engine development](/docs/development/engine)
- [CLI development](/docs/development/cli)

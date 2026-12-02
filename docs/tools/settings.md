---
sidebar_position: 1
title: Settings
---

# Settings

The **Settings** modal is part of [BeatBax Desktop](/docs/tools/desktop). Open it with:

- `Ctrl+,` (Windows / Linux) / `Cmd+,` (macOS)
- **View → Settings…**
- The gear icon in the Copilot panel header (opens the **AI** tab)
- Toolbar `…` → **Settings**

> The [BeatBax web-lite client](/docs/tools/web-client) has no Settings modal — use the toolbar for theme (`Alt+Shift+L`) and word wrap.

## Tabs

| Tab | What it controls |
|---|---|
| **General** | Theme (dark / light / system), toolbar style, panel visibility, compact mixer |
| **Editor** | Auto-save, word wrap, [CodeLens](/docs/tools/editor#codelens-previews) (master toggle plus per-category toggles for `pat`, `seq`, `inst`, and `effect` previews), [beat decorations](/docs/tools/editor#beat-decorations), default BPM, font size, [MIDI step entry](/docs/tools/midi-step-entry) |
| **Playback** | Audio backend, sample rate, default loop, offline render buffer size |
| **Features** | Pattern Grid (includes Pattern Tracker), Hot Reload, AI Copilot, Channel Mixer, Instrument Editor, Song Visualizer |
| **Plugins** | [Sound Chip Plugins](/docs/chips/overview) and [Export Plugins](/docs/exports/overview) — built-in, optional, and [user-installed chip packages](#user-chip-plugins) |
| **AI** | Provider, endpoint, API key, model, interaction mode, Ask song excerpt, model token window, and an **Advanced** section with Edit / Ask reply budgets and reasoning effort — see [BeatBax Copilot](/docs/tools/copilot#reply-budget-and-reasoning-effort) |
| **Advanced** | Log level, debug overlay, debug player exposure, [remote host allowlist](#remote-host-allowlist), reset-all |

Most changes apply **immediately**. Exceptions (noted inline): **Auto-save** and **Audio backend / Sample rate** need a reload. Each tab has **Reset section to defaults**. **Advanced → Reset all settings** clears BeatBax preference keys after confirmation.

## Feature flags

| Feature | Badge | Notes |
|---|---|---|
| **Pattern Grid** | Experimental | Arrangement timeline with section focus, Pos-ruler seek/loop, zoom, arrangement grips, and the [Pattern Tracker](/docs/tools/pattern-tracker) step drawer — [Pattern Grid](/docs/tools/pattern-grid) |
| **Hot Reload** | Experimental | Auto-replay on editor changes (debounced) |
| **AI Copilot** | Beta | Configure provider on the **AI** tab; see [BeatBax Copilot](/docs/tools/copilot) |
| **Channel Mixer** | — | Channel strips and meters when enabled — [Channel Mixer](/docs/tools/channel-mixer) |
| **Instrument Editor** | Experimental | Graphical `inst` editing in a Settings-style modal (off by default) — [Instrument Editor](/docs/tools/instrument-editor) |
| **Song Visualizer** | — | Per-channel waveforms in the right pane — [Song Visualizer](/docs/tools/song-visualizer) |

## User chip plugins

Under **Plugins → User plugins** (Experimental), choose **Install** and pick a packed `.zip` or `.tgz`. The app reloads after install. Each installed plugin can be enabled, disabled, or removed (those actions also reload).

- Use a **built** package archive (for example from `npm pack` / a GitHub Release asset for that package), not a source-checkout zip.
- Allowed package names match `@beatbax/plugin-chip-*` or `beatbax-plugin-chip-*`.
- Desktop installs are separate from CLI `node_modules` / `npm link` copies — a Desktop install does not appear in the CLI, and the reverse is also true.
- The [web-lite client](/docs/tools/web-client) cannot install user chip plugins.

Authors: see [Plugin Development](/docs/development/plugins) and the [chip plugin template](https://github.com/kadraman/beatbax-plugin-chip-template).

## Remote host allowlist

Desktop downloads remote assets, such as [NES DMC samples](/docs/chips/nes#dmc-samples), only from approved hosts. `raw.githubusercontent.com` is always allowed, which covers `github:` references. To use another host, add its hostname (one per line, no scheme, path, or wildcard) under **Advanced → Remote host allowlist** and click **Save allowlist**. **Reset allowlist** returns to the built-in default.

A sample on a host that is not in the list does not play. During playback the **Output** panel shows a `[playback]` warning naming the sample and the host, with a pointer back to this setting.

## Related docs

- [BeatBax Desktop](/docs/tools/desktop)
- [BeatBax Editor](/docs/tools/editor)
- [BeatBax Copilot](/docs/tools/copilot)
- [Channel Mixer](/docs/tools/channel-mixer)
- [Instrument Editor](/docs/tools/instrument-editor)
- [Song Visualizer](/docs/tools/song-visualizer)
- [Pattern Grid](/docs/tools/pattern-grid)
- [Pattern Tracker](/docs/tools/pattern-tracker)
- [MIDI step entry](/docs/tools/midi-step-entry)
- [New Song Wizard](/docs/tools/new-song-wizard)
- [Plugin Development](/docs/development/plugins)
- [Sound Chip Plugins](/docs/chips/overview)
- [Troubleshooting — user chip plugin install](/docs/troubleshooting#desktop-user-chip-plugin-install-fails-or-chip-is-missing)

---
sidebar_position: 0
title: BeatBax Editor
---

# BeatBax Editor

The **BeatBax Editor** is the Monaco-based source editor for `.bax` songs. It is the same editor in [BeatBax Desktop](/docs/tools/desktop) and the [web-lite client](/docs/tools/web-client): syntax highlighting, completions, diagnostics, and folding work in both.

Desktop adds the full IDE layer — CodeLens previews, a glyph margin, beat decorations, and a BeatBax command palette. Web-lite keeps the lighter subset so you can sketch songs in a browser. The [CLI](/docs/tools/cli) has no editor.

## Desktop vs web-lite

| Feature | [Desktop](/docs/tools/desktop) | [Web-lite](/docs/tools/web-client) |
|---------|--------------------------------|------------------------------------|
| Syntax highlighting, completions, folding | Yes | Yes |
| Diagnostics (Problems panel) | Yes | Yes |
| Theme, word wrap, fold | [Settings](/docs/tools/settings) and toolbar | Toolbar (`Alt+Shift+L` for theme) |
| Help panel | Yes (`H` / `?`; click-to-insert) | Yes (`H` / `?`) |
| Auto-save | Settings → Editor | Browser `localStorage` |
| [CodeLens](#codelens-previews) previews | Yes (Settings → Editor) | No |
| [Glyph margin](#glyph-margin) | Yes | No |
| [Beat decorations](#beat-decorations) | Yes (Settings → Editor) | No |
| [Command palette](#command-palette) | Yes (`F1` / `Ctrl+Shift+P` / `Cmd+Shift+P`) | No |
| [MIDI step entry](/docs/tools/midi-step-entry) | Yes | No |

## Using the editor

Type `.bax` as you would in any code editor. Completions are context-aware: they offer chip names, instrument properties, pattern and sequence names, [modifiers](/docs/language/modifiers), [effects](/docs/language/effects), scale roots and modes, import paths, and similar tokens depending on the line under the cursor.

Folding collapses `pat`, `seq`, and other blocks from the gutter or the toolbar fold control. Word wrap keeps long pattern lines visible in a narrow window; turn it off when you want a strict column layout.

Parser errors and warnings appear as editor markers and in the **Problems** panel. **Verify** re-runs the parser. After a song is applied, per-channel mute and solo are available from the mixer (Desktop) or the transport area (web-lite).

### Theme and wrap

**Desktop:** [Settings → General](/docs/tools/settings) for dark / light / system theme, and **Settings → Editor** for word wrap and font size. Toolbar controls toggle wrap and fold as well.

**Web-lite:** there is no Settings modal. Use the toolbar for theme (`Alt+Shift+L`) and word wrap. See the [web-lite client](/docs/tools/web-client#settings).

### Help

`H` or `?` opens the Help panel (syntax reference). On Desktop, many help entries insert a snippet at the cursor when you click them.

## CodeLens previews

CodeLens is **Desktop-only**. Enable it under **Settings → Editor**. Clickable actions appear above `pat`, `seq`, `section`, `inst`, and `effect` lines:

- **Preview** / **Loop** / **Stop** on a `pat` or `seq` — play that pattern or sequence in isolation. Loop re-parses on each pass, so edits you make while looping are heard on the next iteration.
- **Preview** / **Loop** on a `section` header — audition the whole section across bound channels. Inside an advanced `section { … }` block, each `role =` line also gets **Preview** / **Loop** for that role’s generated seq. Beginner `section … use` lines get the header lenses only. These use the same **Sequence previews (seq)** toggle as `seq` lenses.
- Instrument audition on an `inst` line — melodic types show note lenses centred on the type’s default octave (for example **C2**–**C6**); noise / DMC / Spectrum `tone_mix` percussion show **▶ Hit** or **▶ Sample**. Clicking again restarts. See [Instrument Editor](/docs/tools/instrument-editor#preview-and-midi).
- **Edit** on an `inst` line — when the [Instrument Editor](/docs/tools/instrument-editor) feature is enabled, open the Instrument Editor modal, select that instrument, and keep focus on the modal for graphical editing and preview.
- **Edit** on a `pat` line — when [Pattern Grid](/docs/tools/pattern-grid) is enabled, open the [Pattern Tracker](/docs/tools/pattern-tracker) on that pattern. This lens is independent of the pattern preview toggle.
- **Preview** / **Slow** / **Loop** on an `effect` line — play a short phrase with that preset applied (for example `vib`, `arp`, or `port`). **Slow** uses longer notes so slow or wide slides and bends have time to develop.

The preview uses the instrument already associated with that pattern or sequence in a `channel` line; otherwise it uses the first declared instrument. Only one preview plays at a time — starting another stops the current one.

### Choosing which previews appear

Under **Settings → Editor**, **Show CodeLens previews** turns all previews on or off. Below it, separate toggles control **Pattern previews (pat)**, **Sequence previews (seq)**, **Instrument previews (inst)**, and **Effect previews (effect)**. All are on by default. For example, turn off sequence previews if you audition arrangements in [Pattern Grid](/docs/tools/pattern-grid) section focus, but keep instrument audition lenses.

Changing any of these toggles stops the preview that is playing, so a looping preview never keeps going after its **Stop** button is hidden. The **Edit** lenses on `inst` and `pat` lines are not previews and are not affected by these toggles.

Web-lite has no CodeLens. To audition parts in isolation there, apply the song and use mute/solo, or switch to Desktop.

## Glyph margin

The glyph margin (left gutter) is **Desktop-only**. It shows:

- A pulsing playhead on the `pat` (and enclosing `seq`) that is currently playing
- **M** / **S** badges on each `channel` line — click to mute or solo that channel without leaving the editor

## Beat decorations

Beat decorations are **Desktop-only** (Settings → Editor). After a successful parse, notes and rests in patterns are tinted so downbeats and mid-bar steps stand out. They are a visual grid, not a change to the source.

## Command palette

The command palette is **Desktop-only**. Open it with `F1` or `Ctrl+Shift+P` / `Cmd+Shift+P`.

BeatBax commands use short action names for common work (`Go to Definition`, `Quick Export`) and a light category for the rest (`Export: MIDI`, `Arrange: Split Monolithic Channel Sequences`). Many Monaco developer and generic IDE leftovers are hidden so the list stays focused on song authoring.

Commands that need a selection, a symbol under the cursor, [Copilot](/docs/tools/copilot), [MIDI step entry](/docs/tools/midi-step-entry), or [Pattern Grid](/docs/tools/pattern-grid) appear only when those conditions are met.

### Keyboard shortcuts

| Shortcut | Command |
|----------|---------|
| `Ctrl+Shift+D` / `Cmd+Shift+D` | Go to Pattern Definition |
| `Ctrl+Shift+E` / `Cmd+Shift+E` | Extract to Pattern |
| `Ctrl+Shift+T` / `Cmd+Shift+T` | Toggle [Pattern Tracker](/docs/tools/pattern-tracker) (Pattern Grid enabled) |
| `Ctrl+E` / `Cmd+E` | Quick Export (last format) |

Verify from the toolbar or the app **Validate** shortcut (`Alt+V` on Desktop). Audition individual patterns and sequences with [CodeLens](#codelens-previews); edit steps in the [Pattern Tracker](/docs/tools/pattern-tracker); use [Pattern Grid](/docs/tools/pattern-grid) section focus for multi-channel arrangement slices, or the Pos ruler to seek and loop on the full song.

### Right-click menu

The editor context menu always includes a small BeatBax set (for example **Format Document**, **Quick Export**, **List All Definitions…**, **Insert Transform…**, **Syntax Reference…**) and adds more when useful:

| When | Extra commands |
|------|----------------|
| Cursor on a `pat` / `seq` / `inst` / `subpat` reference | **Go to Definition**, **Find All References**, **Rename Definition…** |
| Text selected | **Extract to Pattern**, **Add Selection to Copilot** (Copilot enabled) |
| Cursor on a `pat` or `seq` definition line | **Duplicate Pattern** / **Duplicate Sequence** |
| Pattern Grid feature on and panel visible | **Play Arrangement Slice** |

**Go to Definition** jumps from a reference to its definition (including `subpat=…` on an instrument). It is hidden when the cursor is already on that definition.

### Common commands

| Command | Description |
|---------|-------------|
| **Go to Definition** | Jump to the `pat`, `seq`, `inst`, or `subpat` definition for the name under the cursor |
| **Go to Pattern / Sequence / Instrument Definition** | Same jump, filtered by kind (pattern has a shortcut above) |
| **Find All References** | Open Find on the symbol under the cursor |
| **List All Definitions…** | Quick-pick every `pat` / `seq` / `inst` in the song |
| **Extract to Pattern** | Turn the selection into a new `pat` and replace it with a reference |
| **Duplicate Pattern** / **Duplicate Sequence** | Clone the definition under the cursor |
| **Rename Definition…** | Rename a symbol and update references in the buffer |
| **Format Document** | Normalise whitespace and align `=` in `pat` / `seq` blocks |
| **Insert Transform…** | Quick-pick a [modifier](/docs/language/modifiers) (`oct`, `rev`, `slow`, `fast`, `arp`, …) and insert it at the cursor |
| **Quick Export** | Re-export in the last format used (`Ctrl+E` / `Cmd+E`) |
| **Export: JSON / MIDI / UGE / WAV / …** | Export the current song (see [Export Plugins](/docs/exports/overview)) |
| **Export: Clipboard…** | Copy export text to the clipboard (merges `local:` imports on Desktop) |
| **Validate: Verify Song** | Re-run the parser and show the Problems panel |
| **Generate: Sample Instruments** | Insert a starter `inst` block for the song’s chip |
| **Generate: Sample Pattern** | Insert a placeholder `pat` with 4/4 notes |
| **Channel: Toggle Mute… / Solo…** | Quick-pick a channel to mute or solo |
| **Channel: Instrument Override…** | Context-aware override: channel `inst`, sequence `:inst(name)`, or pattern `inst(...)` |
| **Play Arrangement Slice** | Focus and play the [Pattern Grid](/docs/tools/pattern-grid) section at the cursor (Pattern Grid must be on and visible) |
| **Arrange: Add Section Header Comments** | Insert `# --- Section N: … ---` markers for classic section focus (does not emit `section` / `form`) |
| **Arrange: Restructure Phased Sections into Headers** | Rewrite phased channel-grouped `seq` defs into section header blocks |
| **Arrange: Split Monolithic Channel Sequences** | Split one long `seq` per channel into aligned section sequences |

Prefer authored [`section` / `form`](/docs/language/composition) for new multi-part songs. The **Arrange** commands above keep classic comment-header / multi-seq layouts workable for Pattern Grid.
| **Add Selection to Copilot** | Attach the editor selection as a Copilot context chip |
| **MIDI: Start / Stop / Toggle Step Entry** | Control [MIDI step entry](/docs/tools/midi-step-entry) |
| **Syntax Reference…** | Open the in-app syntax help |

Prefer **CodeLens ▶ Preview** for single-pattern audition. Prefer Pattern Grid section focus (or **Play Arrangement Slice** when the grid is open) for hearing a full arrangement column across channels.

## Related editor tools

These sit around the editor rather than inside it:

- [MIDI step entry](/docs/tools/midi-step-entry) — step notes from a MIDI keyboard (Desktop)
- [Instrument Editor](/docs/tools/instrument-editor) — graphical `inst` editing and preview (Desktop, Experimental)
- [New Song Wizard](/docs/tools/new-song-wizard) — chip picker and starter template
- [BeatBax Copilot](/docs/tools/copilot) — AI edits applied to the buffer (Desktop)
- [Pattern Grid](/docs/tools/pattern-grid) — arrangement timeline, section focus, and grips (Desktop Experimental; cutdown on web-lite)
- [Pattern Tracker](/docs/tools/pattern-tracker) — step editor for `pat` definitions (Desktop Experimental, with Pattern Grid)

## Related docs

- [BeatBax Desktop](/docs/tools/desktop)
- [BeatBax web-lite client](/docs/tools/web-client)
- [Settings](/docs/tools/settings)
- [Tools overview](/docs/tools/overview)
- [Language overview](/docs/language/overview)

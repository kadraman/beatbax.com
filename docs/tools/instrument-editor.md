---
sidebar_position: 3
title: Instrument Editor
---

# Instrument Editor (Experimental)

The **Instrument Editor** is a **desktop-only** Settings-style **modal** for graphically creating and editing instruments. Valid edits can rewrite the matching `inst` line (and Game Boy `subpat` blocks) in the open `.bax` file as an undoable change — there is no new song syntax to learn.

> The Instrument Editor is marked **Experimental** in [Settings](/docs/tools/settings) and disabled by default.

> The [BeatBax web-lite client](/docs/tools/web-client) does not include the Instrument Editor. Use [BeatBax Desktop](/docs/tools/desktop).

## Enabling the editor

1. Open [BeatBax Desktop](/docs/tools/desktop).
2. Press `Ctrl+,` / `Cmd+,` (or **View → Settings…**) to open **Settings**.
3. On the **Features** tab, enable **Instrument Editor**.
4. Close Settings. Open the modal from the toolbar **Instruments** button, **View → Instrument Editor**, `Ctrl+Alt+I` / `Cmd+Alt+I` (while the `.bax` editor has focus), or [CodeLens **Edit**](/docs/tools/editor#codelens-previews) on an `inst` line.

The modal does **not** reopen automatically on app restart. Song playback continues under the dimmed backdrop.

## Opening and selecting instruments

| Action | What it does |
| --- | --- |
| Toolbar **Instruments** | Open the modal on the current instrument (or empty, ready for **New**) |
| `Ctrl+Alt+I` / `Cmd+Alt+I` | Toggle the modal while the caret is in the `.bax` editor (does not insert a character) |
| Modal instrument select | Select an instrument; reveal and highlight its `inst` line **without** focusing Monaco (so preview keys stay on the modal) |
| **Show in editor** | Close the modal and **focus** the selected `inst` (or `subpat`) line so you can type in source |
| CodeLens **Edit** on `inst` | Open the modal, select that instrument, reveal its line, keep focus on the modal |
| Cursor in the editor | Does **not** change Instrument Editor selection |

Escape, backdrop click, or **✕** dismiss the modal (with a dirty-draft prompt when needed). Nested prompts (**Rename**, **Delete**, unsaved draft) close only via their buttons or Escape — not backdrop click.

## Layout

The modal mirrors Desktop Settings: header chrome, **left section nav**, one scrolling content pane, and a **Preview** dock fixed at the bottom on every section.

| Chrome | Contents |
| --- | --- |
| Header toolbar | New / Duplicate / Rename / Delete / Show in editor / Live / Apply / Revert |
| Header identity | Instrument select, Name, Type |
| Left nav | Applicable sections only: **Properties**, **Hardware**, **Waveform**, **Macros**, **Subpattern** (Game Boy). While creating, a **New** page is included. Preview is not a nav item. |

Sections with no applicable fields for the current type are omitted.

## Live edit vs draft

The toolbar **Live edit** control (bolt icon) chooses whether panel tweaks rewrite the `.bax` `inst` line immediately.

| Mode | Behaviour |
| --- | --- |
| **Live edit on** (default) | Each valid field or macro change writes the `inst` line (and attached `subpat` block when rows change) |
| **Live edit off** | Changes stay in a **panel draft** so you can audition without rewriting source. **Apply** (check) writes the draft to the editor; **Revert** (U-turn) discards panel edits and reloads from the current source |

Hover or focus a toolbar icon to see a short hint (not a floating OS tooltip).

If you leave a dirty draft (switch instrument, New, Duplicate, Rename, Delete, copy imported, close the modal, …), the editor asks whether to **Apply**, **Discard**, or **Cancel**. Preference for Live edit is remembered across sessions.

Structural actions (**Create**, **Duplicate**, **Rename**, **Delete**, copy imported) still change the song buffer when confirmed; they are not draft-only.

## Creating instruments

**New** opens a create session (left nav **New** page). Choosing a type, optional plugin template, or copy-from source sets a **create candidate** in memory — nothing is written to the song yet. You can audition in Preview and edit Properties / Hardware / Macros before committing.

| Control | Behaviour |
| --- | --- |
| Name field | Optional; blank auto-names (e.g. `lead`, `lead2`). Typed names must be valid unused local identifiers |
| Type tiles | Blank instrument for that type (plugin `blankContent` when provided) |
| Templates / Copy | Opt-in lists; selecting one replaces the candidate |
| **Create** | Inserts the instrument and switches to editing it on Properties (disabled until a candidate is chosen and the name field has no error) |
| **Cancel** | Leaves the New session (dirty-candidate prompt when the candidate was edited) |

Closing the modal abandons an unfinished New session so the next open shows the selected instrument. If the candidate was edited, Apply / Discard / Cancel runs first — **Apply** inserts the instrument, **Discard** drops the New session, **Cancel** keeps editing.

Song-wide starter kits still come from the [New Song Wizard](/docs/tools/new-song-wizard).

## What you can edit

### List actions

| Action | Behaviour |
| --- | --- |
| **New** | Start a create session (see [Creating instruments](#creating-instruments)) |
| **Duplicate** | Copy fields to a unique name and insert after the original |
| **Rename** | Rename the definition; a checkbox (on by default) rewrites other references to that name in the buffer |
| **Delete** | Confirm removal of the `inst` line; warn if it is still referenced. A dirty draft is resolved (Apply / Discard / Cancel) before the delete confirmation |

Imported instruments (`import "local:…"` / remote) appear **read-only**, with a **Copy into song** action so you can edit a local copy. Editing an import would not update the `.ins` file.

### Fields, hardware, waveform, macros

- **Name** and **Type** stay in the header. Other scalar fields live under **Properties** (duty, width, volume, sample, default note, GM program, UGE note, …). Hidden fields follow the instrument type.
- **Hardware** — parametric **Envelope** and **Sweep** with live shape preview (Game Boy packed `env=` / `sweep=`; NES discrete props). Use dashed **Add** chips to create a field; trash removes it.
- **Waveform** — Game Boy `wave` instruments: draw a 32×4-bit wavetable, paste a 32-nibble hUGE hex string, or apply shape presets (sine, square, saw, triangle). Chips without a waveform schema hide this section.
- **Macros** — graph editors for `vol_env`, `arp_env`, `duty_env`, `pitch_env`, and chip extras (for example SMS `noise_rate_env`). Click/drag to paint; Shift-drag draws a line; set a loop marker (`|n`) or leave the sequence empty to omit the field. On NES **DMC** instruments the Macros area shows an empty-state note (“not available on DMC channels”) instead of inert graphs. NES `arp_env` / `pitch_env` apply to noise as well as pulse and triangle. While a Game Boy instrument has `subpat=` attached, macro graphs are locked.

Field meanings stay chip-specific — see [Instruments](/docs/language/instruments), [Instrument macros](/docs/language/instrument-macros), and the [Sound Chip Plugins](/docs/chips/overview) guides.

### Game Boy subpattern

For local Game Boy instruments, the **Subpattern** section edits native `subpat` tick programs as a single-column row list (Empty / Offset / Vol / Timbre / Fx / Jump / Halt), plus **Add** / remove and go-to-source for the `subpat` definition.

| Action | Behaviour |
| --- | --- |
| **Create** | Insert a uniquely named `subpat` block (default `<inst>_subpat`), set `subpat=` on the instrument, lock macros |
| **Attach** | Point `subpat=` at another song-local table and load its rows |
| **Detach** | Clear `subpat=` from the `inst` line and unlock macros; the `subpat` block stays in the song |

Shared `subpat=` names show a non-blocking note; edits rewrite the shared definition. Invalid structured edits do not write source (write-valid-only). Empty disables the other fields on that row. A fieldless row collapses to Empty on blur, Enter, Add/Remove, or the Empty checkbox — not mid-keystroke (so you can clear and type a negative offset).

See [Instrument macros → native subpat](/docs/language/instrument-macros#subpat) and [Game Boy](/docs/chips/gameboy).

### NES samples

For `type=dmc`, the sample control splits **scheme** (Bundled / Local / HTTPS / GitHub) from **value**. Bundled values are a name dropdown (expanded kit: punch/body drums, 808/909, bass saws, orch hits, voices — see [NES → DMC samples](/docs/chips/nes#dmc-samples)); other schemes use a text field.

| Control | Behaviour |
| --- | --- |
| **Browse…** (Local) | Pick a `.dmc` **inside the saved song’s folder**. The field stores a relative `local:` path (no `..`). Unsaved songs or files outside the song folder leave the field unchanged and show an error |
| **Check** | Resolve the current ref (bundled / local / remote) and report byte length, or why it failed (including a host missing from [Settings → Advanced allowlist](/docs/tools/settings#remote-host-allowlist)) |

Playback may still resolve a hand-typed `local:` path via the song directory, parent folders, or process working directory — Browse stays stricter on purpose when **adding** samples. Details: [NES → DMC samples](/docs/chips/nes#dmc-samples).

Some bundled samples (for example `@nes/bass_saw_c1` or `@nes/voice_ready`) show a suggested **rate** and **base note**. Those are hints only — set playback with `dmc_rate`.

`dmc_level` (0–127) is written for FamiTracker export; BeatBax always plays DMC from DAC level 64.

Use **Trigger sample** in Preview to audition the hit (same oneshot preview as noise).

## Preview and MIDI

Audition uses the same engine path as CodeLens. The Preview dock stays visible on every section. The control layout depends on the instrument **type** (and a few props):

| Preview mode | Typical types | Panel control |
| --- | --- | --- |
| **Melodic** | Pulse, wave, triangle, SMS/Spectrum tone (without noise mix) | Chromatic mini-keyboard; default octave from the type (e.g. wave/triangle **2**, SMS tone3 **3**, leads **4**), overridden by `note=` when that octave is in range **2–7** |
| **Oneshot** | NES/SMS noise, NES DMC; Spectrum/AY with `tone_mix=true` | **Trigger** (named instrument hit) — not a chromatic octave as the pitch source |
| **UGE note** | Game Boy noise | **Trigger** plus a tracker-note strip for `uge_note` clock audition |

| Input | Behaviour |
| --- | --- |
| Mini keyboard (melodic) | Hold to sustain; release to stop; **Z** / **X** change octave |
| Trigger (oneshot / UGE) | Plays a named hit sized to the envelope or sample; key release does not cut the hit short |
| UGE strip | Auditions a temporary `uge_note` only; does not rewrite Defaults unless you edit that field |
| Computer keys | Same mapping while the modal is open and focus is not in a text field or Monaco |
| MIDI | Follows the same mode (sustain for melodic; oneshot hit for Trigger types) when the modal is open |

When the Instrument Editor modal is open, MIDI prefers **audition** over [MIDI step entry](/docs/tools/midi-step-entry) unless transport **Record** is armed.

CodeLens on `inst` lines matches the mode: melodic types show note lenses centred on the type octave; oneshot / UGE types show **▶ Hit** or **▶ Sample** (DMC).

With Live edit off, audition uses the **panel draft** (including unsaved macro or subpat tweaks). While creating, Preview auditions the create candidate.

Invalid drafts never write the editor (write-valid-only). Undo / Redo restores previous text after a successful write.

## Limitations

- Imported instruments are read-only until copied into the song.
- The editor authors existing `inst` / `subpat` grammar only; it does not invent shared wave banks or a multi-column tracker-style subpattern grid.
- SMS tone channels cannot distinguish pitches below about **A2** (10-bit period clamp); the editor defaults tone3 preview to octave **3** so keyboard notes stay distinct.

## Related docs

- [BeatBax Desktop](/docs/tools/desktop)
- [Settings](/docs/tools/settings)
- [BeatBax Editor](/docs/tools/editor) — CodeLens **Edit** and note audition
- [MIDI step entry](/docs/tools/midi-step-entry)
- [Pattern Tracker](/docs/tools/pattern-tracker) — step editor for `pat` definitions
- [Instruments](/docs/language/instruments)
- [Instrument note mapping](/docs/language/instrument-note-mapping)
- [Instrument macros](/docs/language/instrument-macros)
- [NES](/docs/chips/nes#dmc-samples) — DMC sample schemes, Browse vs resolution
- [Game Boy](/docs/chips/gameboy)
- [Sound Chip Plugins](/docs/chips/overview)
- [New Song Wizard](/docs/tools/new-song-wizard)

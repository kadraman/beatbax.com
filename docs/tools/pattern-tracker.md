---
sidebar_position: 5
title: Pattern Tracker
---

# Pattern Tracker (Experimental)

The **Pattern Tracker** is a **desktop-only** drawer for editing one `pat` definition as 16th-note steps. Valid edits rewrite that pattern (and related arrangement text) in the open `.bax` file as a single undoable change — there is no new song syntax to learn.

It docks under the [Pattern Grid](/docs/tools/pattern-grid) and follows the same feature flag. The Grid stays the arrangement timeline; the Tracker is where you change notes, rests, sustains, hits, effects, and inline instruments.

> The Pattern Tracker is marked **Experimental** with [Pattern Grid](/docs/tools/pattern-grid) in [Settings](/docs/tools/settings) and disabled by default.

> The [BeatBax web-lite client](/docs/tools/web-client) does not include the Pattern Tracker or arrangement grips. Use [BeatBax Desktop](/docs/tools/desktop).

## Enabling the tracker

1. Open [BeatBax Desktop](/docs/tools/desktop).
2. Press `Ctrl+,` / `Cmd+,` (or **View → Settings…**) to open **Settings**.
3. On the **Features** tab, enable **Pattern Grid**.
4. Close Settings. The grid appears above the editor; open the tracker with any of the entry points below.

Whether the tracker drawer is open is remembered for the next Desktop session.

## Opening and closing

| Action | What it does |
| --- | --- |
| **View → Pattern Tracker** or the Panels toolbar menu | Toggle the drawer |
| `Ctrl+Shift+T` / `Cmd+Shift+T` | Toggle the drawer |
| Double-click a Pattern Grid block, or select a block and click **Edit** | Open the tracker on that block occurrence |
| CodeLens **Edit** on a `pat` line | Open the tracker on that pattern (shown when Pattern Grid is enabled, independent of CodeLens preview toggles) |
| Tracker header **×** (**Close Pattern Tracker**) | Close the drawer |

While the drawer is open, placing the Monaco caret inside a `pat` statement selects that pattern in the tracker.

Every tracker or arrangement edit applies an undoable range rewrite (`Ctrl+Z` / `Cmd+Z`, `Ctrl+Y` / `Cmd+Y`) and re-parses **straight away**, so the step strip and grid update as soon as you click or type. Typing in Monaco still waits for the usual autosave and parse delay.

## Layout

The tracker sits under the Pattern Grid tracks (not a separate Settings-style modal).

| Chrome | Contents |
| --- | --- |
| Header | Pattern select, cell size **SM** / **MD** / **LG**, **Play** / **Loop** / **Slice**, **New**, **Hear on click**, Close |
| Context chips | When tethered to a Grid block (or a resolved channel): `Ch N · seq · steps A–B · inst`, any sequence item modifier such as `:oct(-1)`, and `Used ×N` or `Unused` |
| Step strip | One cell per 16th-note step; inline `inst` markers sit beside steps without consuming a step; `+` at the end appends a rest |
| Note palette | Octave selector, chromatic notes, Rest, Sustain, Effects, Instrument |

Cells show **raw** `pat` tokens. A tethered `:oct(-1)` (or similar) modifier badge reminds you that Grid playback may sound transformed while the strip still shows the written pitches.

**LG** meets a short-edge target of at least 44px for pointer use. All actions have button equivalents — nothing is hover-only or drag-only.

## Editing steps

| Input | What it does |
| --- | --- |
| Click a cell | Select it (does not rewrite `.bax`) |
| Drag across cells with a palette tool | Paint notes / rests / sustains as one undo step |
| `←` / `→` | Move the selected step |
| `C` `D` `E` `F` `G` `A` `B` | Write a natural note at the current octave |
| `Shift` + `C` / `D` / `F` / `G` / `A` | Write a sharp (`C#` `D#` `F#` `G#` `A#`; `E` and `B` ignore Shift) |
| Digits `2`–`6` | Set the octave preference and, if the selected cell already holds a pitched note, retune that note |
| `↑` / `↓` | Change octave preference only |
| `.`, `Delete`, or `Backspace` | Write a rest (`.`) |
| `_` | Write a sustain (`_`) |

Keyboard entry is active only while focus is inside the tracker panel, so it does not fight Monaco or [MIDI step entry](/docs/tools/midi-step-entry).

### Effects and Instrument

**Effects** and **Instrument** open as popups over the window — cells stay one size. A bottom-right mark means effects are set; a bottom-left mark means an inline instrument override is in force.

| Control | Enabled on | Behaviour |
| --- | --- | --- |
| **Effects** | Notes and hits (sustains inherit from the owning note/hit) | Multiple `<...>` suffixes as tags; built-in effects and `effect name = ...` presets; **Required** fields must be filled (placeholder examples are not values); **Add effect** stays disabled until a type is chosen; **Apply to** `N` notes writes the same suffixes from this note onward; **Save as** writes an `effect` line and uses `<name>` on the note |
| **Instrument** | Notes, hits, and rests (not sustains) | Writes `inst name` from this step onward, temporary `inst(name, N)`, or clears an override |

### New pattern

**New** asks which channel the pattern is for (when channels exist) and suggests the next free `stem_pat` / `stem2_pat` name from that channel’s patterns and instrument.

- Appends `pat name = .` and places the name at the end of that channel’s classic `seq` or `channel` list **without** expanding existing `*` repeats.
- For songs that use `section` / `form` / `channel auto`, **New** also asks where to place the pattern:
  - **Add to section** — appends the name to that channel’s role line only (a one-line `section name use …` may be rewritten as a section block). Other roles stay as they are, so this channel can run a different length in that section.
  - **New section** — creates a section (`part`, `part2`, …), assigns the pattern to the chosen role, repeats each other role’s last pattern so every role is covered, and inserts the section into `form` at the place you choose (default: end). Duplicate section names are refused.

## Playback and audition

| Control | Behaviour |
| --- | --- |
| **Play** | Auditions only the open pattern once |
| **Loop** | Repeats the open pattern until **Stop** |
| **Slice** | Plays all channels together across the tethered Grid block’s window (or the pattern’s first channel occurrence). Disabled when the pattern is `Unused` |
| Step highlight | Lights the sounding 16th (including rests and sustains) during tracker Play/Loop, CodeLens pattern Preview/Loop, Slice, and main transport whenever playback passes through an occurrence of the open pattern |
| **Hear on click** (on by default; remembered on this machine) | Clicking a cell, typing a note, retuning with `2`–`6`, or picking a palette note auditions the pitch (or hit) on the instrument active at that step. Rests stay silent. Song transport keeps playing; clicking during pattern Play/Loop stops that audition and previews the cell instead |

Play / Loop / Slice never rewrite `.bax` text. Read-only patterns can still be auditioned.

The instrument for Play/Loop matches CodeLens pattern preview: an `inst` inside the pattern, otherwise the channel that plays it, otherwise the first instrument in the file.

## Shared patterns

When the tracker is tethered to a block whose pattern appears more than once (`Used ×N`):

| Choice | Behaviour |
| --- | --- |
| **Make unique for this block** | Runs **Clone Unique**, then applies your edit only to the new pattern |
| **Edit all ×N** | Applies the edit to the shared `pat` and remembers that choice for this pattern for the rest of the Desktop session |
| **Clone Unique** (header, beside `Used ×N`) | Forks only that occurrence into a new `pat` (for example `melody_pat` → `melody2_pat`) at any time, without waiting for an edit |

See [Pattern Grid — Arrangement grips](/docs/tools/pattern-grid#arrangement-grips) for linked **Dup**, **Master** / **Linked** badges, and Grid-side **Clone Unique**.

## Flatten-on-edit

Viewing a compact pattern (`*` repeats, `(...)` groups, or quoted token lists) never rewrites source.

On the **first mutating step edit** to a compact `pat`, BeatBax expands it into one step per cell immediately. The header chip warns beforehand (`Repeats — first edit writes every step`). In-RHS comments inside that pattern are dropped; the rewrite is one Monaco undo step — **Undo** restores the compact form.

(Compact classic `seq` lists on the Pattern Grid still ask **Expand?** before the first arrangement rewrite — that confirmation lives on the Grid, not in the tracker.)

## Read-only patterns

Patterns with declaration modifiers (for example `pat bass:oct(-1) = ...`) stay **read-only** in the tracker — edit them in Monaco. Playback and audition still work.

Composition-driven arrangement (`cat(...)`, `alias`, `section`, `form`, `channel auto`) cannot be reordered from Grid grips; the Grid offers **Go to text**. Underlying flat `pat` definitions remain editable here when they have no declaration modifiers.

## Related docs

- [Pattern Grid](/docs/tools/pattern-grid) — timeline, section focus, arrangement grips
- [BeatBax Desktop](/docs/tools/desktop)
- [BeatBax Editor](/docs/tools/editor) — CodeLens **Edit** on `pat`
- [Patterns](/docs/language/patterns)
- [Sequences](/docs/language/sequences)
- [Effects](/docs/language/effects)
- [Composition](/docs/language/composition) — `section` / `form` / `channel auto`
- [Instrument Editor](/docs/tools/instrument-editor)
- [MIDI step entry](/docs/tools/midi-step-entry)
- [Settings](/docs/tools/settings)

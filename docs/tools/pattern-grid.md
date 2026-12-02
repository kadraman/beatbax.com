---
sidebar_position: 4
title: Pattern Grid
---

# Pattern Grid (Experimental)

The **Pattern Grid** is a timeline of the resolved song: one row per chip channel, with pattern blocks laid out in time and a playhead that follows playback.

It is the main surface for **section focus** (hearing one arrangement section across every channel), **Pos-ruler seek and loop** on the full song, and (on Desktop) **zoom / scroll** so long arrangements stay readable. On Desktop it also hosts **arrangement grips** for classic `seq` / `channel` lists and opens the [Pattern Tracker](/docs/tools/pattern-tracker) for step edits.

> On [BeatBax Desktop](/docs/tools/desktop), Pattern Grid is marked **Experimental** in [Settings](/docs/tools/settings) and disabled by default. Enabling it also unlocks the Pattern Tracker and arrangement grips.

> The [web-lite client](/docs/tools/web-client) includes a **cutdown** Pattern Grid (timeline + section focus). Desktop-only extras such as zoom controls, arrangement grips, and the Pattern Tracker are not available there.

## Enabling the grid

### Desktop

1. Open [BeatBax Desktop](/docs/tools/desktop).
2. Press `Ctrl+,` / `Cmd+,` (or **View → Settings…**) to open **Settings**.
3. On the **Features** tab, enable **Pattern Grid**.
4. Close Settings. The grid appears above the editor.

The transport bar stays in sync with the grid playhead.

### Web-lite

Open [app.beatbax.com](https://app.beatbax.com) and apply a song — the cutdown grid is available in the web-lite UI without a Settings feature flag.

## Reading the timeline

Each row is a `channel` from the song. Blocks are the patterns (and sequence items) that channel plays, sized by **musical step length** so you can see how parts line up across voices.

Block widths respect [sequence and pattern modifiers](/docs/language/modifiers) such as `:slow`, `:fast`, `:pal`, `:off`, `:pick`, `:chunk`, and `:shuffle` — the same expanded lengths playback uses, not just raw pattern note counts.

Use the grid to:

- See the arrangement without scanning every `seq` line
- Watch the playhead during **Play** / **Live**
- Mute or solo a channel from the row (same state as the [Channel Mixer](/docs/tools/channel-mixer))
- Spot channels that run shorter or longer than the others
- **Focus and play** one section across all channels (see below)
- On Desktop, **select a block** and reorder, duplicate, clone, or delete it in its classic sequence — or open it in the [Pattern Tracker](/docs/tools/pattern-tracker) to edit steps

The grid remains the **arrangement timeline**. Step-level note edits happen in the Pattern Tracker. Classic arrangement edits from the selected-block bar rewrite `seq` / `channel` lists in the `.bax` source as undoable changes; Monaco typing and **Apply** / **Live** still refresh the blocks after a parse.

## Section lane and section focus

When your song has identifiable top-level sections on each `channel` line, the grid shows a **section lane** (a **Seq** row above the channel rows).

| Action | What it does |
| --- | --- |
| Click a section **name** | **Focus** that section — highlights the column in the grid, decorates matching `seq` lines or the authored `section` block in the editor, and scopes transport playback. Does **not** start audio. |
| Click **▶** on a section | **Focus and play** that section on all overlapping channels. |
| Right-click a section | **Focus section** or **Play section** from the context menu. |

While **section focus** is active:

- **F5** plays the focused section (full song when focus is off)
- **F8** stops playback but **keeps** section focus
- **F6** focuses the section at the editor cursor (no play)
- **Esc** exits section focus
- **Alt+←** / **Alt+→** moves to the previous / next section
- The status bar shows a read-only **Section focus** pill
- An **Exit focus** control appears in the editor overlay
- Transport **loop**, when enabled, loops the focused section

During **section playback**, the grid playhead and per-channel cursors track progress **inside the focused column** only — not across the full song timeline. After **Stop** (**F8**), the playhead returns to the start of that column while focus stays on.

Section focus builds a temporary slice of the song (same `inst` / `pat` / `seq` definitions, narrowed `channel` lines) and plays it through the normal transport — your editor buffer is never modified.

### Editing while focused

After **Apply** or **Live** re-parses the song, an active section focus **rebinds** to the same section (matched by authored `section` name, `# --- Section … ---` headword, or primary `seq` name) and refreshes grid highlights and editor decorations to the new line numbers.

- If the focused section **grows or shrinks** (for example you add bars to `lead_intro`), the focus window and slice playback follow the updated boundaries.
- If that section is **removed** from the song, focus exits and the status bar explains why.
- If the section **was playing** when the source changed, playback restarts on the updated slice after rebind.

### Switching sections during playback

- **Alt+←** / **Alt+→**, or choosing another section in the lane, **starts playing** the new section when slice playback is already running.
- When focus is on but playback is **stopped**, switching sections only updates focus and highlights — it does not start audio until you press **F5** or **▶**.

### Pattern blocks in channel rows

| Action | What it does |
| --- | --- |
| **Click** a pattern block | Select that occurrence and jump the editor cursor to its `pat` definition |
| **Click** a different occurrence of the same pattern | Move selection to that occurrence |
| **Click** the selected block again | Clear selection |
| **Double-click** a block, or click **Edit** in the selected-block bar | Open that occurrence in the [Pattern Tracker](/docs/tools/pattern-tracker) |

While a pattern is open in the Tracker, matching blocks on the grid show a tether outline (even if block selection is cleared). A selected or tracker-open block stays full opacity.

Pattern blocks do **not** enter section focus on Desktop — use the section lane, **F6**, or the command palette (below).

## Arrangement grips

On Desktop, selecting a pattern block shows a **selected-block bar** for classic `seq` definitions and top-level `channel … seq|pat …` lists. Composition lanes (`cat(...)`, `alias`, `section`, `form`, `channel auto`) stay read-only here — the bar explains why and offers **Go to text** (or **Text**) to reveal the statement in Monaco. Underlying flat `pat` definitions can still be edited in the Pattern Tracker when they have no declaration modifiers.

| Control | Behaviour |
| --- | --- |
| **Edit** | Open the selected occurrence in the [Pattern Tracker](/docs/tools/pattern-tracker) |
| **◀** / **▶** | Move the block earlier or later in its sequence (keeps item modifiers such as `:oct(-1)` and channel `inst` / `speed` / `lock` clauses) |
| **Dup** | Insert another **linked** reference to the same `pat` name (does not create a new `pat` definition) |
| **Clone Unique** | Fork only this occurrence into a new `pat` (for example `melody_pat` → `melody2_pat`), insert the definition with the other `pat` lines, rewrite this slot, and retarget selection / tracker to the new pattern |
| **Del** | Remove this occurrence from the sequence |

When the same `pat` name appears more than once on a channel lane (for example after **Dup**):

- The first occurrence is badged **Master** (gold edge, full opacity)
- Later occurrences are badged **Linked** (dashed border and muted hatch; full opacity when selected or open in the tracker)
- A pattern that appears once has no badge
- Editing Master or Linked still changes the shared `pat` until you **Clone Unique** (or choose **Make unique** from the Tracker)

When several channels reference the same `seq`, the bar notes which channels change together.

### Compact sequences

Viewing a compact classic `seq` (`pat*4`, `(a b)*2`, spaced repeats such as `name * 3`) never rewrites source. On the **first mutating** arrangement action (**◀**, **▶**, **Dup**, **Del**, **Clone Unique**), BeatBax asks **Expand?** before writing an explicit token list. **Cancel** leaves the text unchanged. Confirming is remembered per statement for the rest of the Desktop session.

(Compact `pat` definitions expand immediately on the first Tracker step edit — see [Pattern Tracker — Flatten-on-edit](/docs/tools/pattern-tracker#flatten-on-edit).)

## Supported song layouts

Prefer authored [`section` / `form`](/docs/language/composition) for new multi-part songs. Classic multi-seq layouts still work when each `channel` line lists the same number of **top-level** `seq` references in the same order.

| Layout | Typical shape | Section lane |
| --- | --- | --- |
| **Structured** | Two or more authored `section`s plus a `form` (or classic `# --- Section N: … ---` comment blocks with cross-channel `seq` defs) | Full section lane. For `section` / `form`, labels use the section name and focus highlights the authored `section` block (generated `<section>_<role>` seqs have no `seq name =` lines). Comment-header songs highlight the comment + role `seq` lines. |
| **Phased** | Matching `seq` tokens per channel (`intro`, `main`, `bridge`, …) without section headers | Slice play and column highlight work; editor grouping is weaker |
| **Monolithic** | One long `seq` per channel for the whole song, or a song with only **one** authored `section` | Focus selects the **entire** timeline; pat-block navigation and **F6** on individual pats still work. Comment headers alone do **not** create Pattern Grid sections on a monolithic song. |

After a successful parse, BeatBax may show **info** diagnostics on the first `channel` line suggesting layout improvements. Those hints prefer migrating to `section` / `form` with `channel auto` (or `role` + `form`). Classic alternatives remain available.

### Arrangement layout commands

Open the [command palette](/docs/tools/editor#command-palette) (`F1` or `Ctrl+Shift+P` / `Cmd+Shift+P`) and search for:

| Command | Purpose |
| --- | --- |
| **Play Arrangement Slice** | Focus and play the section at the editor cursor (only when Pattern Grid is on and visible) |
| **Arrange: Add Section Header Comments** | Insert `# --- Section N: … ---` markers for classic structured layouts (does not rewrite into `section` / `form`) |
| **Arrange: Restructure Phased Sections into Headers** | Rewrite channel-grouped phased `seq` defs into section header blocks (opt-in buffer edit) |
| **Arrange: Split Monolithic Channel Sequences** | Split one long `seq` per channel into aligned section sequences (opt-in buffer edit) |

These three **Arrange** commands are the classic local transforms. They do not convert a song into `section` / `form` syntax. [BeatBax Copilot](/docs/tools/copilot) can propose the same classic fixes when diagnostics mention section focus — confirm in chat to run the matching command locally without a model round-trip. When you ask Copilot to improve section focus in Edit/Ask, it prefers authored `section` / `form` / `channel auto` over comment headers.

## Keyboard shortcuts (section focus)

| Key | Action |
| --- | --- |
| **F5** | Play (focused section when section focus is on) |
| **F6** | Focus section at cursor (no play) |
| **F8** | Stop (keeps section focus) |
| **Esc** | Exit section focus |
| **Alt+←** | Previous section (while focused) |
| **Alt+→** | Next section (while focused) |

## Pos ruler — seek and loop

Above the section lane, the **Pos** row is an interactive timeline for the **full song** (separate from section focus).

| Gesture | Result |
| --- | --- |
| **Click** the ruler | Sets a green **pending start** flag. **Play** begins there; **Stop** returns to the beginning. |
| **Click** while playing | Seeks playback to that block (ahead or behind). |
| **Click** while paused | Stops at the clicked position. |
| **Drag** across the ruler | Sets a blue **loop range** on all rows and turns transport **Loop** on. **Play** repeats that range; drag the handles to adjust; **✕** clears it. |
| Transport **Loop** off | The range dims and **Play** ignores it until Loop is on again. |
| **Alt+click** / **Alt+drag** | Snaps to steps instead of pattern boundaries. |

While a loop is active, clicking the ruler turns Loop off and sets a new start flag. Pause / resume inside the loop does not drift. Seeking mid-note retriggers the remaining sustain from that point.

Section focus still uses a temporary song slice for one column. The Pos ruler seeks and loops the **resolved full song**.

## Zoom and scroll

For long songs, the grid no longer always stretch-fits every step into the panel (which made blocks too small to click). Desktop Pattern Grid zoom (session-only; resets when you open another song or create a new file):

| Control | Behaviour |
| --- | --- |
| **Auto** (default) | Keeps a readable minimum scale from the panel width. Short songs still fit with no scrollbar; long songs use the minimum scale and **scroll horizontally**. Widening the panel shows more of the song before scrolling. |
| **Fit** | Forces the whole arrangement into the viewport (blocks may shrink below the readable minimum). |
| **−** / **+** | Zoom out / in (leaves Auto for an explicit scale). |
| **Ctrl+wheel** / **Cmd+wheel** | Zooms about the step under the pointer. |
| **Shift+wheel** / trackpad horizontal scroll | Pans when content overflows. |

Channel mute/solo labels stay sticky while the ruler, section lane, and channel tracks scroll together. Playhead, loop range, start flag, and section-focus column stay aligned with the underlying steps at every zoom. Dragging a loop or start handle near the edge of the visible track **autoscrolls** so you can keep adjusting.

These controls are separate from the Monaco **View → Zoom In / Out / Reset** shortcuts (`Cmd+=` / `Cmd+-` / `Cmd+0`), which only change editor font size.

Web-lite Pattern Grid zoom is not available yet.

## Section focus vs Pos ruler

| | Section focus | Pos ruler |
| --- | --- | --- |
| Scope | One named section column (temporary song slice) | Full resolved song |
| How you set it | Section lane, **F6**, command palette | Click / drag on **Pos** |
| Loop | Transport Loop repeats the focused section | Dragged blue range, gated by transport Loop |

## Related docs

- [Pattern Tracker](/docs/tools/pattern-tracker) — step editor, Clone Unique / Make unique, Play / Loop / Slice
- [BeatBax Desktop](/docs/tools/desktop)
- [BeatBax web-lite client](/docs/tools/web-client)
- [BeatBax Editor](/docs/tools/editor) — command palette commands, CodeLens **Edit** on `pat`
- [Composition](/docs/language/composition) — `section` / `form` / `channel auto`
- [Sequences](/docs/language/sequences)
- [Channels](/docs/language/channels)
- [Modifiers](/docs/language/modifiers)
- [Channel Mixer](/docs/tools/channel-mixer)
- [BeatBax Copilot](/docs/tools/copilot)
- [Settings](/docs/tools/settings)

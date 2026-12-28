# Proposal

Planned for: **v0.9.9 · More test releases before 1.0** (a user request, 2026-12-27)

## Why

openDJ already detects seven song-structure sections (`Intro`, `Verse`, `Build`, `Chorus`, `Drop`, `Breakdown`, `Outro`) and displays them as a bar under the overview and as flags on the scrolling waveforms. DJs comparing song-structure views in other tools also want to read each section straight off the waveform body itself—colored by phrase—and optionally frame each section with a full-height tinted box, sticky label, and active-section border.

## What Changes

- **`Phrases` waveform color style** (`RGB | 3-Band | Stems | Mono | Phrases`): colors each waveform column by its phrase section (`Intro`, `Verse`, `Build`, `Chorus`, `Drop`, `Breakdown`, `Outro`), lifting dark hues via a WGSL helper derived from `PHRASE_COLORS` so they remain legible on black and shading from dim (quiet) to bright/white (high-frequency hits) like `Mono` (`Style::Tone`). Falls back to `RGB` when a track has no phrases yet or on live decks (`p.live == 1u`). Saved as `waveform_color` 5 (menu index 4, shader `p.style == 6u`).
- **Full-height tinted section boxes** (`PHRASES: Off | Flags | Boxes`): adds a `Boxes` display mode alongside `Flags` and `Off` (saved under `phrase_boxes`). Draws each phrase section as a full-height tinted background behind the beat grid and waveform, a tinted header band with a sticky label as wide sections scroll past, and a crisp `1.5 px` colored border around the active (playing) section. Works with `Phrases` style (enabled automatically the first time `Phrases` style is picked) and with `RGB`, `3-Band`, `Stems`, or `Mono`.
- **Wave menu & Settings**: widens the Wave menu popup to `384px` to fit five `Style` choices cleanly, adjusts `ChoiceTiles` width in Settings when more than 4 tiles are shown, replaces the `PHRASES` switch with `Off | Flags | Boxes` (pairing `LYRICS` on the `EQ` row), adds a **Section display** (`Flags | Boxes`) setting under **Settings › Appearance › Phrases**, and adds a 3-section preview icon for `Phrases` style.

## State model

- Existing keys `phrases_visible` (overview bar), `phrase_flags_visible` (scrolling flags), `PHRASES_LABELS`, `PHRASES_ON_KEY`, and `PhraseView` stay unchanged.
- `phrase_boxes` (bool, default `false`) is orthogonal to bar/flags visibility:
  - Wave menu **Off** calls `pick_phrases(0)` (leaving `phrase_boxes` untouched).
  - Wave menu **Flags** calls `pick_phrases(3)` if currently `0`, then `pick_phrase_boxes(false)`.
  - Wave menu **Boxes** calls `pick_phrases(3)` if currently `0`, then `pick_phrase_boxes(true)`.
  - Display shows `Off` when `phrases == 0`, `Boxes` when `phrase_boxes`, else `Flags`. Legacy saved `1` (Overview-only) and `2` (Waveform-only) keep their partial visibility until **Off** is picked.
  - **Settings › Appearance › Phrases › Section display** toggles only `phrase_boxes`.
- First time `Phrases` style is chosen (`waveform_color = 5` / menu index 4), if `phrase_boxes` is not yet present in `settings.json`, `choose_phrase_boxes(true)` is called once. Once written, subsequent picks never override the DJ's choice.
- `deck_display.rs` fetches `all_phrases` whenever `show_phrases || show_flags || phrases_style`, and passes phrase data to `overview_frame` whenever `show_phrases || (phrases_style && !player)` (including in 2-Deck layout) and to `scrolling_frame` whenever `show_flags || phrases_style`. `set_phrase_marks(bool)` independently controls whether the 6 px overview bottom bar (suppressed in 2-Deck where Slint `PhraseBars` draws the strip) or scrolling flags render.
- Live decks (`draw_live`) set `set_phrase_boxes(false)` and `set_phrase_marks(show_flags)`; in the shader `Style::Phrases` falls back to RGB when `p.live == 1u`.
- `struct Params` adds a dedicated trailing `phrase_opts: vec4<u32>` (`x`: show phrase bar/flags, `y`: full-height section boxes) in both Rust and WGSL rather than overloading `tempo_count`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `waveforms`: `Phrases` color style and full-height tinted section boxes with active border and sticky header label.

## Out of Scope

- Changing song-structure detection or adding neural structure models.
- Splitting `Pre` vs `Build` phrase labels.
- Updating `crates/tablet` or phone remote waveform shaders (remote falls back to RGB as with `Stems`).

## Impact

`crates/waveform` (`Style::Phrases`, `set_phrase_marks`, `set_phrase_boxes`, `phrase_opts`, `waveform.wgsl`, `frame_bench.rs`), `crates/app` (`wave_look.rs`, `deck_display.rs`, `prefs/pages.rs`, `prefs/events.rs`), `crates/app/ui` (`wave_look.slint`, `main_bars.slint`, `wave_height.slint`, `preferences.slint`), `website/docs/src/content/docs/guide/decks.md`.

## Performance

`Style::Phrases` computes its per-column tint inside `wave_ink` (`fs_columns`, once per column on scrolling views). `Boxes` adds one `phrase_at` loop per pixel only when enabled (with header/label SDF work gated to the header band height); `Boxes` defaults to off on existing styles so existing `frame_bench` layouts stay unchanged. A new `4 decks Phrases Boxes` layout in `frame_bench` measures its cost directly.

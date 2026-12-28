# Tasks

## 1. Phrases style and section boxes

- [x] 1.1 Add `Style::Phrases`, `set_phrase_marks`, `set_phrase_boxes`, and dedicated `phrase_opts` uniform to `opendj-waveform` (`waveform.wgsl` + `lib.rs`) with GPU render tests (`phrases_style_colors_sections_and_falls_back_to_rgb`, `phrase_boxes_tint_full_height_and_outline_the_active_section`, `hiding_phrase_marks_keeps_phrases_style_colors_without_the_bar`) and `frame_bench` layout `4 decks Phrases Boxes`
- [x] 1.2 Wire `WaveLook`, `deck_display.rs` (including 2-Deck overview phrase data and `draw_live` opt-out), Wave menu (`wave_height.slint`, `main_bars.slint`), Settings › Appearance (`prefs/pages.rs`, `prefs/events.rs`), and `ChoicePicture` / `ChoiceTiles` (`preferences.slint`) with `wave_look.rs` unit tests (`waveform_color` 5 round-trip, one-time auto-enable of `Boxes`, explicit choice not overridden)
- [x] 1.3 Update `website/docs/src/content/docs/guide/decks.md` with the **Phrases** style, **Off / Flags / Boxes** control, and **Settings › Appearance › Phrases › Section display**

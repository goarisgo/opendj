## ADDED Requirements

### Requirement: Phrases waveform style
The Wave panel's **Style** choice SHALL include **Phrases**: each section of a track's waveform colored by its phrase (`Intro`, `Verse`, `Build`, `Chorus`, `Drop`, `Breakdown`, `Outro`) and shaded from dim on quiet passages to lighter/white on high-frequency hits, on both large scrolling waveforms and overviews. Dark phrase hues SHALL be lifted so waveform bodies remain legible on black. When a track has no phrases, **Phrases** style SHALL fall back to `RGB`.

#### Scenario: Colored by section
- **WHEN** **Phrases** style is selected for a track with `Intro`, `Drop` and `Chorus` phrases
- **THEN** each section's waveform body draws in its phrase's hue (blue-leaning for `Intro`, red-leaning for `Drop`, green-leaning for `Chorus`)

#### Scenario: Track without phrases
- **WHEN** **Phrases** style is selected for a track with no phrase markers
- **THEN** the waveform renders in `RGB`

### Requirement: Full-height phrase section boxes
The Wave panel's **Phrases** row SHALL offer **Off**, **Flags** and **Boxes**, and **Settings › Appearance › Phrases** SHALL offer **Section display** (`Flags` or `Boxes`). In **Boxes** mode, each phrase section SHALL draw as a full-height tinted box behind the beat grid and waveform, with a tinted header band and label on scrolling waveforms that stays visible while a wide section scrolls past, and a crisp colored border framing the active section containing the playhead.

#### Scenario: Tinted section boxes and active border
- **WHEN** **Boxes** mode is enabled and the playhead sits inside the `Drop` section
- **THEN** the background above and below the waveform peaks is tinted in each section's color, and the `Drop` section's border is brighter than inactive sections

#### Scenario: Sticky section label while scrolling
- **WHEN** a wide phrase section scrolls across the left edge of the scrolling waveform in **Boxes** mode
- **THEN** the section's header label stays visible inside the section until the section ends

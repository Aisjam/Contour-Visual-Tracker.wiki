# COPPER RASTER

[Home](Home) · [Section index](visuals--canvas)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `30` hex · 48 decimal · CANVAS family.** Raster colour bands combine with saved artwork.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **COPPER RASTER**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. With ALGORITHM selected, X → ART CANVAS opens BANK / IMAGE / SOURCE. Choose saved CTG/CTA artwork and either Full Composite, Background or a named layer. Unsaved canvas edits are not mirrored.
4. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Band Count | Adjusts band count within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.4 normalised (approximately `66`) |
| PA3 | P1C | Phase | Offsets the cyclic pattern position rather than selecting a new source. | 0 normalised (approximately `00`) |
| PA4 | P1D | Palette Shift | Adjusts palette shift within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.3 normalised (approximately `4D`) |
| PB1 | P2A | Brightness | Scales the visible image intensity; it does not repair a missing source. | 0.65 normalised (approximately `A6`) |
| PB2 | P2B | Speed | Signed integrated motion rate: 00 reverse, 7F/80 hold, FF forward. | Retained shared value |
| PB3 | P2C | Image Mix | Blends the selected source image with the algorithm-generated treatment. | Retained shared value |
| PB4 | P2D | Contrast | Separates lighter/darker field values; extremes can remove intermediate detail. | Retained shared value |

## How the image is made

Band Count/Phase define bars, Palette Shift/Speed cycle colour, Image Mix controls source contribution and Brightness/Contrast shape output.

Canvas sampling uses reusable premultiplied RGBA buffers at 80×60, 160×120 or 320×240 by quality. Missing/invalid source artwork produces transparent output while retaining its reference. The ALGORITHM picker may show DEMO ART; that preview fallback is not the active instrument source.

[Shared Canvas controls: addressing, clock, sampling, centre, audio depth and feedback](visuals--artwork-sources)

## Try it

Use a simple silhouette, set Image Mix to retain it and increase Band Count until the bars are distinct.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled COPPER RASTER capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Canvas.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# TEXTURE KALEIDOSCOPE

[Home](Home) · [Section index](visuals--canvas)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `36` hex · 54 decimal · CANVAS family.** Saved artwork folds into a texture kaleidoscope.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **TEXTURE KALEIDOSCOPE**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. With ALGORITHM selected, X → ART CANVAS opens BANK / IMAGE / SOURCE. Choose saved CTG/CTA artwork and either Full Composite, Background or a named layer. Unsaved canvas edits are not mirrored.
4. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Symmetry | Controls repeated angular folds; Canvas symmetry interpolates closed integer counts. | 0.4 normalised (approximately `66`) |
| PA3 | P1C | Rotation | Adjusts rotation within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.6 normalised (approximately `99`) |
| PA4 | P1D | Zoom | Sets the base source magnification around the configured centre. | 0.5 normalised (approximately `80`) |
| PB1 | P2A | Centre | Adjusts centre within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0 normalised (approximately `00`) |
| PB2 | P2B | Zoom Speed | Adjusts zoom speed within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |
| PB3 | P2C | Distortion | Controls the amount of coordinate/field deformation. | Retained shared value |
| PB4 | P2D | Brightness | Scales the visible image intensity; it does not repair a missing source. | Retained shared value |

## How the image is made

Symmetry blends adjacent closed integer symmetries, avoiding an open polar seam. Rotation/Zoom Speed animate it; Centre and Distortion shape the fold.

Canvas sampling uses reusable premultiplied RGBA buffers at 80×60, 160×120 or 320×240 by quality. Missing/invalid source artwork produces transparent output while retaining its reference. The ALGORITHM picker may show DEMO ART; that preview fallback is not the active instrument source.

[Shared Canvas controls: addressing, clock, sampling, centre, audio depth and feedback](visuals--artwork-sources)

## Try it

Select asymmetric artwork, stop speeds and choose symmetry. Add slow rotation, then zoom.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled TEXTURE KALEIDOSCOPE capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Canvas.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# CANVAS SINE SCROLLER

[Home](Home) · [Section index](visuals--canvas)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `37` hex · 55 decimal · CANVAS family.** Saved lettering or artwork scrolls with two independent sine displacements.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **CANVAS SINE SCROLLER**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. With ALGORITHM selected, X → ART CANVAS opens BANK / IMAGE / SOURCE. Choose saved CTG/CTA artwork and either Full Composite, Background or a named layer. Unsaved canvas edits are not mirrored.
4. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Scroll Speed | Adjusts scroll speed within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.65 normalised (approximately `A6`) |
| PA3 | P1C | Direction | Selects the movement orientation; for Canvas Sine Scroller it spans a full turn. | 0 normalised (approximately `00`) |
| PA4 | P1D | Amplitude | Adjusts amplitude within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.35 normalised (approximately `59`) |
| PB1 | P2A | Frequency | Sets spatial wave repetition; it is not automatically a rate in hertz. | 0.4 normalised (approximately `66`) |
| PB2 | P2B | Phase | Offsets the cyclic pattern position rather than selecting a new source. | Retained shared value |
| PB3 | P2C | Wave Speed | Adjusts wave speed within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |
| PB4 | P2D | Secondary Wave | Adjusts secondary wave within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |

## How the image is made

Direction spans a full turn. Main Wave Speed and secondary Wave 2 Speed have separate phases; Line/Column in the Canvas panel chooses displacement orientation.

Canvas sampling uses reusable premultiplied RGBA buffers at 80×60, 160×120 or 320×240 by quality. Missing/invalid source artwork produces transparent output while retaining its reference. The ALGORITHM picker may show DEMO ART; that preview fallback is not the active instrument source.

[Shared Canvas controls: addressing, clock, sampling, centre, audio depth and feedback](visuals--artwork-sources)

## Try it

Use a saved text strip, choose a horizontal scroll direction and modest amplitude. Add the secondary wave only after the first is clear.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled CANVAS SINE SCROLLER capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Canvas.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

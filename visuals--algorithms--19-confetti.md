# CONFETTI

[Home](Home) · [Section index](visuals--move)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `13` hex · 19 decimal · MOVE family.** A bounded emitter launches glyph particles with gravity and finite life.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **CONFETTI**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Shape | Options: STRIP, CROSS, DIAMOND, RING. Stored as normalised choice positions. | STRIP |
| PA3 | P1C | Emission Pattern | Adjusts emission pattern within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.65 normalised (approximately `A6`) |
| PA4 | P1D | Emission Rate | Forward rate: 00 stopped → FF fastest; simulation history does not reverse. | 0.65 normalised (approximately `A6`) |
| PB1 | P2A | Launch Force | Adjusts launch force within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.5 normalised (approximately `80`) |
| PB2 | P2B | Gravity | Adjusts gravity within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |
| PB3 | P2C | Lifetime | Adjusts lifetime within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |
| PB4 | P2D | Colour | Changes the theme-derived colour treatment, not an arbitrary RGB value. | Retained shared value |

## How the image is made

Emission Pattern and Rate control new particles; Launch Force, Gravity and Lifetime control their trajectory. Rate is forward-only; no reverse simulation history is retained.

## Try it

Use DIAMOND, a modest emission rate and short lifetime. Increase gravity and compare the resulting arc.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled CONFETTI capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Confetti.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

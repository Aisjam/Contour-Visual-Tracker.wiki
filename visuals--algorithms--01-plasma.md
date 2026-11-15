# PLASMA

[Home](Home) · [Section index](visuals--cell)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `01` hex · 1 decimal · CELL family.** Overlapping sine fields create moving colour bands.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **PLASMA**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Frequency | Sets spatial wave repetition; it is not automatically a rate in hertz. | 0.5 normalised (approximately `80`) |
| PA3 | P1C | Warp | Adjusts warp within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.5 normalised (approximately `80`) |
| PA4 | P1D | Bands | Adjusts bands within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.5 normalised (approximately `80`) |
| PB1 | P2A | Flow | Adjusts flow within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.5 normalised (approximately `80`) |
| PB2 | P2B | Colour | Changes the theme-derived colour treatment, not an arbitrary RGB value. | Retained shared value |
| PB3 | P2C | Scale | Changes the field/object framing while preserving the selected algorithm. | Retained shared value |
| PB4 | P2D | Camera | Adjusts camera within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |

## How the image is made

Frequency sets 2–27 spatial cycles in the field calculation; Warp bends one axis with a sine, Bands multiplies the wrapped colour field and Flow advances its phases. This uses smoothed cell presentation.

## Try it

Increase Frequency for finer bands, then add Warp. Compare Flow at zero and above zero.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled PLASMA capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Plasma.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

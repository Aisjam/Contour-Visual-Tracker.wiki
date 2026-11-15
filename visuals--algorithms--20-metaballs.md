# METABALLS

[Home](Home) · [Section index](visuals--move)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `14` hex · 20 decimal · MOVE family.** Moving influence fields merge into blobs, membranes or contours.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **METABALLS**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Style | Options: BLOB, MEMBRANE, CONTOUR, GLOW. Stored as normalised choice positions. | BLOB |
| PA3 | P1C | Motion | OFF, DRIFT, ORBIT, SWIRL, PULSE, FLOW. OFF holds phase. | OFF |
| PA4 | P1D | Speed | Signed integrated rate: 00 reverse, 7F/80 stop, FF forward. | 0.68 normalised (approximately `AD`) |
| PB1 | P2A | Count | Sets the bounded number of generated elements. | 0.5 normalised (approximately `80`) |
| PB2 | P2B | Radius | Sets the extent of the ring, lens or influence region in this algorithm. | Retained shared value |
| PB3 | P2C | Merge Threshold | Sets the field threshold at which neighbouring metaball regions merge. | Retained shared value |
| PB4 | P2D | Colour | Changes the theme-derived colour treatment, not an arbitrary RGB value. | Retained shared value |

## How the image is made

Count and Radius set overlapping fields; Merge Threshold changes which parts join. Style chooses the field presentation and Motion supplies site movement.

## Try it

Choose BLOB and ORBIT. Increase Radius until nearby regions merge, then adjust Merge Threshold.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled METABALLS capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Metaballs.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

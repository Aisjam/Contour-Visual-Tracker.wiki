# TRUCHET CUT

[Home](Home) · [Section index](visuals--mask)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `26` hex · 38 decimal · MASK family.** A repeated Truchet-style tile field becomes a cut stencil.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **TRUCHET CUT**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Tile Set | Options: ARCS, DIAGONALS, LOOPS, CROSS. Stored as normalised choice positions. | ARCS |
| PA3 | P1C | Motion | OFF, DRIFT, ORBIT, SWIRL, PULSE, FLOW. OFF holds phase. | OFF |
| PA4 | P1D | Speed | Signed integrated rate: 00 reverse, 7F/80 stop, FF forward. | 0.68 normalised (approximately `AD`) |
| PB1 | P2A | Tile Size | Adjusts tile size within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | 0.5 normalised (approximately `80`) |
| PB2 | P2B | Connection Bias | Adjusts connection bias within this algorithm’s bounded geometry/field. Stored range 00–FF; no universal physical unit. | Retained shared value |
| PB3 | P2C | Cut | 00 is opaque; FF is transparent. Intermediate values select ranked holes, not uniform opacity. | Retained shared value |
| PB4 | P2D | Colour | Changes the theme-derived colour treatment, not an arbitrary RGB value. | Retained shared value |

## How the image is made

Tile Set selects connectivity motifs; Tile Size and Connection Bias alter topology. Motion/Speed move it while Cut sets how much is transparent.

Mask pixels draw fully opaque. Cut changes ranked coverage: it is not uniform transparency. Put this on a lower-numbered lane than the image it should reveal. Cut-only changes reuse the cached rank field. Quality bounds for masks are 80×60, 160×120 and 320×240.

## Try it

Choose a tile set, make tiles large enough to read and vary Connection Bias before adding movement.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled TRUCHET CUT capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/TruchetCut.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

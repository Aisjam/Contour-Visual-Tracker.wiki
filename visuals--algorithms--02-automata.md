# AUTOMATA

[Home](Home) · [Section index](visuals--cell)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**VIS selector `02` hex · 2 decimal · CELL family.** A seeded cellular simulation grows or dies according to neighbour rules.

## Open and edit

1. Open VIS from Mixer with Select+Left, or follow a visual instrument reference from Phrase. Choose a V0–VF slot with L1/R1.
2. Open Y MATRIX, select PA1 ALGORITHM and choose **AUTOMATA**. In a selector edit, A+Up/Down opens its browser; A chooses and B cancels the browser.
3. Select a control with the D-pad, hold A and adjust. Left/Right edits by one, Up/Down by sixteen for byte values; named choices step one option. Release A to apply; B cancels the numeric draft.

## Parameter map

PA1 is the algorithm selector. The seven controls below occupy PA2–PB4. Raw continuous controls are `00–FF`, normalised to 0–1; their labels do not imply hertz, degrees or percentages unless a physical mapping is stated. The first four have per-algorithm recall. PB2–PB4 retain shared values when switching algorithms, so they have no independent first-selection defaults here.

| Cell | Tracker command | Control | Range / behaviour | Initial value on first selection |
| --- | --- | --- | --- | --- |
| PA2 | P1B | Rule | Options: COLONIES, MAZE, CORAL, CRYSTAL, WAVES. Stored as normalised choice positions. | COLONIES |
| PA3 | P1C | Evolution Speed | Forward rate: 00 stopped → FF fastest; simulation history does not reverse. | 0.55 normalised (approximately `8C`) |
| PA4 | P1D | Population | Sets seeded cell occupancy; sufficient changes reseed Automata. | 0.35 normalised (approximately `59`) |
| PB1 | P2A | Persistence | Controls how much previous structure remains visible as the field evolves. | 0.4 normalised (approximately `66`) |
| PB2 | P2B | Disturbance | Adds new irregular activity to the simulation; can keep an otherwise settled field changing. | Retained shared value |
| PB3 | P2C | Colour | Changes the theme-derived colour treatment, not an arbitrary RGB value. | Retained shared value |
| PB4 | P2D | Scale | Changes the field/object framing while preserving the selected algorithm. | Retained shared value |

## How the image is made

Five rules have different birth/survival masks. Population changes greater than 0.02 reseed the simulation. Persistence retains a fading image of older live cells; Disturbance introduces random live cells. Evolution is bounded and does not run backwards.

## Try it

Start with COLONIES, moderate Population and nonzero Evolution Speed. Increase Disturbance if the field dies out.

Assign this V slot to a Phrase note, play it, then open Compositor to check the result in the arrangement. Compare one change at a time. These are proposed exploration steps, not a recorded visual acceptance test.

## Automation and saving

The table lists the exact row-major P commands for these controls. A VIS Table can override them independently of TRACKER MATRIX; Phrase matrix automation needs its opt-in source. VFX routes and performance macros contribute runtime values without overwriting the base. Check those contributors if a manual edit seems ineffective. Save CTV for the visual preset and CTP for the arrangement/Table assignment.

[Modulation and transition catalogue](visuals--modulation--index) · [Layering and compositor](visuals--layering)

## What should be here

| Documentation still to add |
| --- |
| A labelled AUTOMATA capture, a short animation showing each control, and a measured multi-lane handheld example. The control map is source checked; the exercise has not been visually verified. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Algorithms/Automata.cpp`
- `src/core/visualiser/VISRegistry.hpp`
- `src/core/visualiser/VISControls.hpp`
- `src/render/VIS/VISMatrixEditor.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

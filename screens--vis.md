# VIS

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Prepare a visual note. Open VIS from Mixer with Select+Left, choose a V slot, open the matrix and select an algorithm. For an image algorithm first save artwork and select its BANK/IMAGE/SOURCE. Assign that V slot to a Phrase note, then play and view Compositor. A missing image source is transparent; the picker-only demo image is not saved artwork.

## Screen controls and behaviour

VIS edits a visual instrument and its response to musical signals. Choose an algorithm, then decide which part should respond: for example, route a beat-driven VFX source to a transform and adjust its depth. The base setting remains distinct from the changing modulation.

Enter with Select + Left from Mixer. Select + Right returns to Mixer; Select + Up opens Compositor. A Phrase visual reference also routes its instrument-navigation action here. Dedicated slots V0–VF are separate from audio instrument slots. Selecting an unused dedicated slot can create its visual definition.

| Gesture outside dialogs | Result |
| --- | --- |
| L1/R1 tap | Select the previous/next visual instrument in the header; macro interception can defer the tap until release. |
| A | Cycle the retained glyph-stamp choice. |
| B tap/release | Cycle the retained visual effect-preset selector. |
| L2/R2 | Shared macro identities in the integrated application; see the mutation-history limitation below. |
| Select tap | Toggle visual information. |
| Y | Show/hide the 4×4 parameter matrix while not editing a value. |
| X outside matrix | Open VIS INSTRUMENTS. |
| Left stick | Orbit/rotate the visual camera, subject to the algorithm's camera behaviour. |
| Right stick X / Y | Change procedural speed / global scale. |
| Start | Shared transport; L2+R2+Start explicitly stops. |

The retained VIS handler has L2/R2 mutation-history actions, but the current application macro controller consumes those trigger taps without forwarding them. Treat mutation-history button access as unavailable through this integrated route until reconciled; the older VIS control description alone does not establish it.

The four macro buttons are L1/R1/L2/R2. A held macro captures joystick input and prevents that captured gesture from also moving the VIS camera. With no macro held, joystick events can reach the visual controls while the macro controller also accumulates positions. Do not describe these as mutually exclusive modes. To edit a supported matrix assignment, focus the parameter, hold its macro button and A, adjust the signed depth, then release A to commit; B cancels and X removes the assignment. Macro button + Y opens its colour choice. Hold macro button + B, then press A to reset its runtime position.

### Parameter matrix

D-pad selects one of sixteen cells. Hold A and use directions to edit; release A to apply. Left/Right makes a fine adjustment and Up/Down a coarse one; B cancels. Named selectors step one choice at a time. B outside a numeric edit closes the matrix. The edit previews on screen before committing. The matrix can hide after six seconds of inactivity outside its active editing/dialog states.

PA1 selects the algorithm. PA2–PB4 are seven algorithm-specific controls. PC and PD select/configure the two modulation functions and their destinations. Use the individual algorithm page: Colour, Scale, Camera and Cut are not universal positions.

| Focus and action | Overlay |
| --- | --- |
| X on PA1 | VIS PRESETS. |
| X on PC1, PD1, PC4 or PD4 | Source/routing configuration for VFX 1 or 2. |
| A on PC4 or PD4 | Categorised destination picker. |

Source/routing uses Up/Down to choose a row and Left/Right to edit. It exposes SOURCE, LANE, DEPTH, INVERT, TRACKER MATRIX, MODE, NEUTRAL OFFSET, CLAMP MIN/MAX, ROUTE and PIVOT X/Y/Z. B or Y closes it. Source choices include Auto, Master, Bass, Mid, Treble, Tracker and Internal. Depth changes by 0.05; pivot coordinates by 0.1. Supported routing modes depend on the destination.

The destination picker uses the shared side menu. Choose a category, then a destination with A. B from a category returns to the category list. Choosing a destination enables its route and opens routing at MODE. Tracker Matrix opts into the selected tracker lane's register automation; disabling it or stopping playback restores the authored matrix rather than rewriting base values.

### Visual instruments, presets and themes

VIS INSTRUMENTS contains NEW VIS INSTRUMENT, CTV PRESETS, IMPORT LEGACY VIS and CHANGE THEME. New/import uses a free V0–VF slot; a full bank reports an error. Import requires legacy visual state to exist.

VIS PRESETS offers LOAD CTV, SAVE NEW CTV, QUALITY LOW/NORMAL/HIGH and PRESET BANK. Presets live under `data/Visualiser`. Save New chooses an unused numbered CTV filename rather than overwriting another. For a selected instrument, Load CTV delegates to the shared preset-bank loading workflow. The bank is the shared preset overlay, not a second independent VIS file manager.

Change Theme opens the current preset's theme list. A accepts; cancelling returns to VIS INSTRUMENTS. A visual theme changes visual output, not the application UI theme. Source, destination, preset and instrument dialogs block macro assignment; Select-navigation and shared transport retain their application-level priority.

[All 56 visual algorithms, sources, modulation and transitions](visuals--index)

## What should be here

| Documentation still to add |
| --- |
| An annotated VIS screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_VISUAL.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

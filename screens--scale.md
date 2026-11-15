# Scale

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Constrain new notes without rewriting old ones. Open from Groove with Select+Up, select a slot/root, then enable ENTRY. Try note insertion in Phrase. PLAY is a separate switch for runtime quantisation; LIGHT is a separate display choice. Return and disable ENTRY to restore unconstrained entry. Existing stored notes remain unchanged.

## Screen controls and behaviour

Scale separates note entry, degree-based editing, playback quantisation and visual highlighting. You can enable one without enabling the others. Changing these options does not rewrite existing Phrase notes.

Navigation: Select + Up from Groove enters Scale; Select + Down returns. Select + Left opens Art Canvas. The twelve columns describe pitches relative to the chosen root.

| Gesture or field | Result |
| --- | --- |
| D-pad | Move among header, NOTE, EN, OFF, DEG, settings, track assignments and toolbar. |
| B + Left/Right | Switch scale slots, wrapping 00–0F. |
| A + directions on slot/root | Change slot or root one unit in the relevant direction. |
| A on name | Open name keyboard. |
| Hold A on NOTE | Audition through the remembered available instrument; release A to stop. |
| A on EN | Toggle that pitch's enabled flag. |
| A + Left/Right on OFF | Adjust by one cent. |
| A + Up/Down on OFF | Adjust by one semitone; source clamps offsets at ±2400 cents. |
| A+B on OFF | Reset the offset to zero. |
| DEG | Read-only degree number; disabled pitches show `--`. |
| A + directions on GLOBAL | Select the global default scale slot. |
| A on ENTRY / DEGREES / PLAY / LIGHT | Toggle constrained entry / degree edits / playback quantisation / highlighting. |
| A on MODE | Cycle NEAREST, UP, DOWN. |
| A + directions on TRK | Choose GL inheritance or slot 00–0F; assignments clamp. |
| A + Left/Right on TUNE | Adjust reference tuning by 0.01 Hz. |
| A + Up/Down on TUNE | Adjust by 1 Hz, clamped to 220–880 Hz. |
| A on LOAD / SAVE | Open preset list / save-name keyboard. |
| Select+Y / Select+R2+Y | Undo/redo project transactions when available. |

The radial MENU action opens RESET CHROMATIC, DUPLICATE TO NEXT and LOAD PRESET. Duplicate moves to the next slot and replaces it with the current definition; inspect the destination before using it. LOAD imports one definition. SAVE writes a scale preset using the existing container; an existing destination requires overwrite confirmation.

The name keyboard uses Start to submit, or its SAVE/CANCEL actions. Naming requires 1–32 printable ASCII characters. The preset list shows factory entries before user files. Failed loads remain in the menu with an error. Overwrite uses the shared confirmation dialog.

## What should be here

| Documentation still to add |
| --- |
| An annotated Scale screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_TRACKER.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

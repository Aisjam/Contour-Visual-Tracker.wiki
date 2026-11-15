# Phrase

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Write a four-note pattern. Select NOTE at steps 00, 04, 08 and 0C and insert with A. Hold A+directions to change pitch, and set a valid INST and nonzero VEL. Press Start to loop the Phrase. Add OFF with B then A on an empty NOTE to end a sustain; repeat on OFF for CUT. Save the project after checking the sound.

## Screen controls and behaviour

Phrase exposes all sixteen steps and their detailed fields: NOTE, VEL, INST and three FX command/value pairs. Its contour is another view of those events, useful for moving the timing of a complete node.

Navigation: Select + Left opens Roll; Right normally opens INST. A visual instrument reference redirects to VIS. Select + Down on a managed synth reference opens Synth Edit; a visual reference can open VIS. Other Down contexts remain in Phrase.

| Gesture | Result |
| --- | --- |
| Left/Right in the grid | Change step. |
| Up/Down in the grid | Change field; FX command/value have separate stops. |
| A | Insert or remember the focused value; FX command insertion completes on release. |
| A + Left/Right | Adjust a value by one, or cycle FX commands. |
| A + Up/Down | Change note by octave or numeric value by hexadecimal 10; on an FX command, open its browser. |
| A + B | Cut the focused field to the clipboard, or cut selection. |
| Hold B then press A on empty NOTE | Insert OFF; repeating on OFF gives CUT. Otherwise the combination cuts the field. |
| Select+B | Begin selection; subsequent uses expand to the whole current field, then whole Phrase. |
| D-pad after releasing Select | Extend selection. |
| B in selection | Copy and exit. |
| Select+A in selection | Cut and exit. |
| Select+A without selection | Paste at the current cursor. |
| A + directions in selection | Adjust populated selected fields, preserving blanks. |
| A on a single-step selected TBL/auxiliary-Table field | Clone its Table definition and change that reference. |
| X | Capture TEMP; next X restores and consumes it. |
| Select+Y / Select+R2+Y | Undo/redo available local history. |
| Up above NOTE | Enter contour-node focus. |
| Left/Right on contour | Visit populated nodes. |
| L1/R1 on contour | Change field context at the same node. |
| A + Left/Right on contour | Move the complete node in time when valid. |
| A + Up/Down on contour | Change that node's pitch by one semitone. |
| Down on contour | Return to NOTE in the grid. |

Paste is field-sensitive. Pasting FX values requires compatible existing commands; command copies carry their values. Invalid bounds or incompatible data reject the operation. A node can contain an instrument or effect without a note.

The compatibility radial provides Pattern Fill at upper-left and ONION SKIN at lower-right. Onion Skin shows neighbouring lanes as inactive reference geometry; it does not create editable targets. The setting belongs to device preferences. The radial MENU action opens COPY / CUT / PASTE / CLEAR / UNDO, with FX added on an FX row: Left/Right chooses, A executes, B dismisses. CLEAR does not replace the clipboard.

## What should be here

| Documentation still to add |
| --- |
| An annotated Phrase screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_TRACKER.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

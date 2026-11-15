# Roll

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Inspect several lanes together. Enter from Chain with Select+Right. Move to a note, hold A and change its pitch, then open Phrase with Select+Right to inspect the same event in detail. Return and check that repeated uses of the same Phrase also reflect the edit. X TEMP can restore a local experiment until its context is invalidated.

## Screen controls and behaviour

Roll lets you inspect notes across lanes without opening each Phrase separately. A short Chain repeats against a longer one in this view. You still edit the referenced Phrase, so repeated appearances can change together.

Navigation: Select + Left opens Chain; Right opens the current Phrase. The application calls the Phrase allocator for an empty Roll context when entering Phrase; allocation can fail if no slot is available. No ordinary vertical scene destination is assigned.

| Gesture | Result |
| --- | --- |
| Left/Right | Visit NOTE, combined INST/VEL and progressive FX fields, then neighbouring steps. Blank steps expose NOTE only. |
| Up/Down | Move between active resolved lanes, retaining a valid field. |
| A on NOTE | Insert remembered note and missing companions; can allocate the referenced Phrase. |
| Tap/release A on INST/VEL | Insert a missing visible component, then alternate instrument and velocity focus. |
| Tap/release A on FX | Insert a missing visible component, then alternate value and command focus. |
| A + Left/Right | Edit by one; on an FX command, cycle commands. |
| A + Up/Down | Edit pitch by octave or numeric value by hexadecimal 10; on an FX command, open the FX browser. |
| Tap/release B | Clear the displayed component; on NOTE, clear the whole event. |
| Hold B, press A on NOTE | Insert OFF, or change OFF to CUT. |
| Hold B + Left/Right | Scrub a Phrase at a time, preserving the step within it; show PHRASES overview. |
| Release B after scrubbing | Close overview without clearing the note. |
| Select+B | Begin selection; repeat to cancel. D-pad extends after Select is released. |
| B while selecting | Cancel selection. This is not Phrase's copy action. |
| A on a selected TBL/auxiliary-Table FX | Clone the referenced Table. |
| X | Store local Phrase TEMP; next X restores and consumes it. |
| Select+Y / Select+R2+Y | Undo/redo local edits while their history remains valid. |

Holding A for an edit suppresses its release-time field toggle. FX2 appears when FX1 is authored; FX3 follows FX2. Existing later effects remain reachable after an earlier one is cleared. Local TEMP/history resets on a different resolved Phrase or an external revision.

Roll selection supports Fill and Table-reference cloning. The inspected Roll editor does not implement Phrase-style selection clipboard copy/paste, so those gestures are intentionally absent. The compatibility radial opens Fill at upper-left and pattern presets at lower-right. With no selection, presets target the selected lane's full Roll span. Contextual MENU on FX opens the FX browser directly.

## What should be here

| Documentation still to add |
| --- |
| An annotated Roll screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_TRACKER.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

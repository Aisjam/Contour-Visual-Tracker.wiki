# Table

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Make a pitch variation inside a held sound. First assign an unused Table ID and enable TABLE ON in the source instrument/synth. Enter with Select+Right, put transpose values on several rows and choose TABLE TIC in the assignment panel. Trigger a new note: the Table begins at row 00. TRN is relative to that note; a blank row returns its transpose contribution to neutral. Browsing a different Table does not reassign the source.

## Screen controls and behaviour

A Table provides its own sixteen-step sequence of transpose, velocity and FX for an instrument voice. Its graph is a document preview; it is not a measured audio waveform. Blank TRN and VEL cells return those Table contributions to neutral.

Navigation: Select+Right opens Table from INST, a selected synth or the Phrase-context VIS editor. Select+Left returns to its source. Browsing a missing Table does not allocate one or reassign the source.

| Gesture | Result |
| --- | --- |
| Left/Right | Change Table step. |
| Up/Down | Move through TRN, VEL and FX command/value rows. |
| A | Insert remembered numeric data; on command, open the FX picker. |
| A + Left/Right; A + Up/Down | Edit by one; edit by hexadecimal 10. Numeric values wrap in their supported range. |
| A + B | Clear field; FX value resets to its default, while clearing a command clears its pair. |
| B + Left/Right; B + Up/Down | Browse IDs by one; by sixteen. ID browsing clamps at its limits. |
| Select+B, then D-pad | Select a rectangle. |
| B / A+B in selection | Copy / cut. |
| Select+A | Paste with field matching, clipped at step 0F. |
| A + Left/Right in selection | Shift selected content. |
| A + Up/Down in selection | Adjust numeric values by hexadecimal 10, preserving blanks. |
| Select+B on a TBL reference, release, tap/release A | Clone its referenced Table to a free ID. |
| X | Store a local Table checkpoint; later X restores it. Current Table code retains the checkpoint after restore. |
| Select+Y / Select+R2+Y | Undo/redo local Table edits. Changing Table or external revisions invalidate local history. |
| B then Select / B then Start | Momentary mute / solo of the Phrase's sequence lane; release B first to latch. |

The radial MENU action opens COPY, CUT, PASTE, DELETE, INTERPOLATE, SHIFT LEFT, SHIFT RIGHT and CLONE TABLE. Up/Down selects, A executes, B dismisses. Interpolation needs numeric endpoints; FX interpolation additionally needs a compatible command across the range. CLONE TABLE applies to the focused TBL reference; it is not a blanket duplicate-current-Table action.

The picker can store more commands than Table playback executes. Audio Tables execute ARP, ARC, PBN, VIB, VOL, PAN, OFF, KIL, TBL, TIC, HOP and THO, plus legacy arpeggio compatibility commands. Visual Tables additionally use the sixteen matrix addresses with their own supported navigation/release subset. See the Table execution reference for the source-checked list.

[Audio and visual Table execution](reference--table-execution)

## What should be here

| Documentation still to add |
| --- |
| An annotated Table screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_TRACKER.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

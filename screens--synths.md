# Synths

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Allocate a synth. On an empty cell press A, select a current model and confirm. Its S ID is independent of its grid position. Select+Down opens Synth Edit. Stretch can add adjacent allocation cells within the budget; a preview must be applied before capacity changes. Save the project to preserve the allocation.

## Screen controls and behaviour

Synths organises synth modules and their voice allocation. An occupied cell represents an allocation unit, not a tracker lane. A synth ID can be referenced by notes in the arrangement independently of where its cells sit.

Enter with Select+Down from INST. Up returns; Down opens Synth Edit for a selected allocated module.

| Control | Result |
| --- | --- |
| D-pad | Move cell cursor or extend selection |
| A on an empty cell | Open model picker |
| Up/Down, A, B in model picker | Choose model, confirm, cancel |
| B | Clear selection; does not delete by itself |
| A + B in either order | Request confirmed deletion of selected module |
| B + Left/Right | Previous/next module |
| B + Up/Down | Previous/next occupied cell |
| L1/R1 | Previous/next module |
| Select + B | Begin/clear rectangular selection |
| Select + A | Paste compatible copied patch |
| Select + Y / Select + R2 + Y | Undo/redo available project transactions |
| Hold Y, choose direction, release | Open/run structural tools |
| Y, Y | Repeat eligible previous Undo/Redo command |

### Structural radial and previews

Clockwise from Up: CREATE or SWAP SYNTH, STRETCH, REDO, JOIN, CLONE, MOVE, UNDO, MORE. MORE contains CHOP, RANDOM, MANAGE and SYNTH ENSEMBLES. Availability depends on the selected module, selection, compatible models and remaining capacity.

In a placement preview, D-pad changes the proposed path or position, A applies and B discards. Stretch adds adjacent free cells; moving back into the previous cell trims the tail. Move translates the module. Clone offers the displayed patch/voice options. Join can ask whether the anchor sound should replace other selected patches. Read that confirmation before committing.

CHOP splits voice groups; the original anchor keeps its ID, so newly split modules need their own note assignments. RANDOM chooses a mutation strength or restores the previous patch. MANAGE opens name/preset tools, confirmed deletion or Undo. SYNTH ENSEMBLES opens the existing ensemble preset workflow with its own browser/confirmation; it is not automatic allocation into any arbitrary shape.

[Individual synth manuals and model-specific control tables](synths--index)

## What should be here

| Documentation still to add |
| --- |
| An annotated Synths screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_SOUNDS.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

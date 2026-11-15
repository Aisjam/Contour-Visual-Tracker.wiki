# INST EXT

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Give a sample an amplitude envelope. Enter from INST with Select+Up. Choose a free modulation slot, set ADSR, destination VOL and a positive amount. Adjust attack/decay/sustain/release, then trigger and release a sustained sample note. If the recording ends first, its EOF still ends playback; use an appropriate loop when learning long releases.

## Screen controls and behaviour

INST EXT gives the selected sample instrument four modulation slots. Use an envelope for a change tied to a note, or an LFO for a repeating movement. The destination says what the movement affects.

Enter with Select+Up from INST. Down returns to INST; Up reaches POOL.

| Control | Result |
| --- | --- |
| D-pad | Choose modulation slot and field |
| L1/R1 | Previous/next instrument |
| A + Left/Right | Fine value change |
| A + Up/Down | Coarse value change |
| A + direction on type/destination/wave/trigger | Step the supported choices |

Rows expose type, destination and signed amount, followed by envelope or LFO controls. LFO rows do not use the envelope's last column; the cursor is kept within their available fields. No separate destination popup is opened by this handler: choices are edited inline. Shared navigation, radial and transport rules still apply outside a modal.

## What should be here

| Documentation still to add |
| --- |
| An annotated INST EXT screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_SOUNDS.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

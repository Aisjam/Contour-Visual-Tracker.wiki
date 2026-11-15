# POOL

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Find and reuse a sound. Enter above INST EXT, browse a populated slot and audition while stopped. Change its name/tag if needed, then Select+Left returns to Phrase with the instrument remembered for entry. Use EXPORT for a reusable CTI. Clearing a slot does not remove its external sample file.

## Screen controls and behaviour

POOL is the project's instrument catalogue. Use it to find, label, audition, copy, rearrange, import or export sounds without editing notes. A populated slot can exist without a playable sample.

Enter with Select+Up from INST EXT. Down returns; Right opens INST; Left opens Phrase and remembers the selected instrument for note insertion.

| Control | Result |
| --- | --- |
| D-pad | Select slot and column |
| B + Left/Right | First/last slot |
| B + Up/Down | Move eight slots |
| A on ID/NAME | Open naming for a populated slot |
| A on TAG | Open tag/colour picker |
| A on FAV | Toggle favourite on release |
| A + Up/Down on ID/NAME | Swap neighbouring instrument slots and remap Phrase references |
| A + directions on PAN | Fine/coarse signed percentage edit |
| A + B | Reset field; ID/NAME asks before clearing the instrument |
| Hold Select, then B | Copy instrument or typed TAG/FAV/PAN value |
| Select + A | Paste compatible content; replacing an instrument asks first |
| Start | Audition when stopped; stop when playing |
| Select + Start | Request Song playback |
| Hold B, then Select | Momentary current-track mute |
| Hold B, then Start | Momentary current-track solo |
| Release B first / other button first | Latch / restore the temporary mix change |
| B + Select + Start | Clear mute/solo |
| L2 + R2 + Start | Explicit stop |
| Y | Open EXPORT / IMPORT actions |

Copy and mute depend on press order. The mix chord has a short settling window so the three-button clear can replace the pair. VOL is displayed as unavailable; it is not a hidden fader.

EXPORT opens a selection of all instruments or favourites. Up/Down chooses rows, A chooses the set and then activates EXPORT/CANCEL; B closes. IMPORT uses the CTI browser and asks before replacing an occupied slot. Clearing a definition does not delete its external WAV. Naming additionally accepts Start; tags use B to apply and Select to cancel.

## What should be here

| Documentation still to add |
| --- |
| An annotated POOL screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_SOUNDS.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

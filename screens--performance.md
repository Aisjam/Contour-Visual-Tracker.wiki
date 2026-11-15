# Performance

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Make a temporary effect move. Start playback, select a lane in TRACKS and press A to arm it. Move to an enabled FX bus, hold A and move the left stick. Release A: normal sends return and the FX point resets. Macro positions behave differently and need their own reset gesture.

## Screen controls and behaviour

Performance is for changing what the listener hears while the arrangement keeps its place. Arm lanes for a temporary effect move, mute a part or use the two sticks to move macro positions. Arming does not rewrite notes or instrument sends.

Enter with Select+Right from Mixer or Select+Down from Chain. Left returns to Mixer; Up reaches Chain.

| Control | Result |
| --- | --- |
| Up/Down | Choose TRACKS or FX SEND BUSES |
| Left/Right | Select lane or bus |
| A on a lane | Toggle its runtime arm flag |
| Hold A on a bus | Replace armed lanes' normal routing with that bus while held |
| Left stick while holding A on a bus | Move the temporary FX point |
| Release A | Restore normal sends; reset the temporary FX point |
| Hold B, then press Select | Momentary mute toggle for selected lane |
| Hold B, then press Start | Momentary solo |
| Release B first after mute/solo | Latch the result |
| Release Select/Start first | Restore previous state |
| B + Select + Start | Clear shared mutes/solo |
| Select + Start on a lane | Stop/suppress that lane until next playback start or Song cue |
| Start | Shared play/pause when not consumed by a performance chord |
| L2 + R2 + Start | Explicit transport stop |
| Macro buttons and sticks | Shared signed macro controls described earlier |

The temporary FX point and macros behave differently. The FX point resets when A is released. Macro points stay where you leave them until reset. Moving the cursor, leaving, opening a modal, stopping or losing controller focus also cancels a held FX route. OFF buses cannot take over the dry signal.

## What should be here

| Documentation still to add |
| --- |
| An annotated Performance screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_PROJECT_MIX.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

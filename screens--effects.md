# Effects

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Add a shared delay. Enter from Mixer with Select+Down, choose SB1 and assign DELAY with ON enabled. Set a moderate feedback and a beat division. Return to INST or Synth Edit and raise SB1 while retaining DRY. If no echo is heard, check routing and the instrument send before increasing feedback.

## Screen controls and behaviour

Effects assigns processors to the four shared send buses. Put a delay on a bus, then send a sound to it from INST or Synth Edit. The bus is shared: changing it affects every sound already routed there.

Enter with Select+Down from Mixer; Select+Up returns.

| Control | Result |
| --- | --- |
| D-pad | Choose bus and row |
| A + direction on assignment | Select effect type |
| A + direction on ON/BYPASS | Toggle enabled state |
| A + Left/Right on continuous value | Fine edit |
| A + Up/Down on continuous value | Coarse edit, normally sixteen stored units |
| A + direction on choices | Step a choice rather than a continuous amount |
| A + direction on ROUTE | Choose MASTER/NEXT/BOTH where available; SB4 stays MASTER |
| Hold Y, Down+Right, release Y | Open Effects preset tools |
| Macro button + A on supported continuous field | Begin shared macro assignment |

Available assignments include OFF, REVERB, DELAY, MOD, DISTORT, FILTER, GRANULE, LOOPER, MULTI MOD, TAPE, TREMOLO and EQ. The rows change with the processor. A choice may clamp at its boundary even when a continuous value wraps.

On the Looper action row only: hold A and press Left to capture, Right to play, Up to overdub or Down to clear. Actions occur once per press and are queued for a sequencer step. They are actions, not editable numeric values.

Preset browsing and replacement use their own menu/browser and confirmation overlays. OFF or bypass does not erase stored parameters; tails can continue after a routing change.

## What should be here

| Documentation still to add |
| --- |
| An annotated Effects screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_PROJECT_MIX.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# HOP tracker command

[Home](Home) · [Section index](reference--fx--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**HOP** · Navigation command.

## Meaning

JUMP TO A LOCAL CHAIN STEP AT THE NEXT STEP BOUNDARY, WITHIN THIS TRACK'S REGION.

## Enter and check

1. In Phrase choose an FX command field; use A+Up/Down to open its picker. Roll also exposes the picker on an FX command.
2. Choose HOP and edit the associated value. Left/Right changes one unit, Up/Down a coarse unit where that command permits.
3. Use a known instrument and a short repeating Phrase. Change only this command and compare the next applicable event.
4. Clear the command/value pair if you do not want it stored; clearing a runtime-persistent command row is not automatically a reset of every already-running state.

## Table support

| Context | Execution |
| --- | --- |
| Audio instrument/synth Table | Executed by TablePlayback |
| Visual Table | Supported visual override/navigation/release command |

In an audio/visual Table, HOP packs repeat count X and row Y: `41` jumps to row 1 four times, then continues and rearms. X=0 repeats indefinitely. In Phrase it requests a local Chain-step jump, so the same byte is not the same operation.

## Values and lifecycle

Values are hexadecimal bytes unless the picker supplies an enumeration or special widget. A packed value uses its two nibbles as separate fields; a signed value can interpret FF as −1. Use the meaning above rather than assuming a percentage. Playback support can additionally depend on sample mode, prepared asset, filter, preset bank or synth architecture.

[Command lifetime, precedence and reset rules](reference--fx-lifecycle) · [Full Table execution matrix](reference--table-execution)

## What should be here

| Documentation still to add |
| --- |
| A command-specific pattern with exact expected output and boundary/reset checks; audit physical units against the selected backend before presenting a numerical recipe. |

## Evidence and verification

Repository sources used for this page:

- `src/core/tracker/FxRegistry.hpp`
- `src/core/input/FxPicker.hpp`
- `src/core/audio/TablePlayback.hpp`
- `src/core/tracker/TableData.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# P4A tracker command

[Home](Home) · [Section index](reference--fx--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**P4A** · ModMatrix command.

## Meaning

Address primary slot 13, displayed PD1 on a four-by-four synth/VIS panel. For INST this family addresses modulation cells according to the slot’s ADSR/LFO type. For a synth it addresses the engine’s primary control; for VIS it addresses its matrix. The same command can therefore have different units and effects by instrument.

## Enter and check

1. In Phrase choose an FX command field; use A+Up/Down to open its picker. Roll also exposes the picker on an FX command.
2. Choose P4A and edit the associated value. Left/Right changes one unit, Up/Down a coarse unit where that command permits.
3. Use a known instrument and a short repeating Phrase. Change only this command and compare the next applicable event.
4. Clear the command/value pair if you do not want it stored; clearing a runtime-persistent command row is not automatically a reset of every already-running state.

## Table support

| Context | Execution |
| --- | --- |
| Audio instrument/synth Table | Not executed by the current audio Table interpreter |
| Visual Table | Supported visual override/navigation/release command |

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

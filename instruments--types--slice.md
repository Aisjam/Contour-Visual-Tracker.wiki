# SLICE sample mode

[Home](Home) · [Section index](instruments--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

SLICE uses a prepared sample and its slice markers so notes/commands can address portions of one recording. It does not create a new WAV for every marker.

## Create and trigger slices

1. Assign a usable sample in INST and open EDIT.
2. Use Add Slice, Even Slice or Auto Slice. Review the proposed boundaries before confirming.
3. Confirm the marker draft. The slicing tool enables Slice mode; commit the relevant sample metadata/file changes through the displayed save actions.
4. Return to Phrase and use SLC to select a prepared slice index before triggering a note.
5. Audition adjacent indices and check their boundaries before arranging the pattern.

In slice-preview dialogs Up/Down chooses a value/button, Left/Right changes it, L2 increases the adjustment step, A confirms and B discards. Whole-sample slicing differs from selection-region audio processing.

## Limits and persistence

The tracker command selects a prepared slice index; an unavailable index cannot manufacture audio. SLC is a note-scoped sample command. FWD/REV/PING/LOOP support belongs to the sample backend, but exact boundary results depend on the prepared slice/loop metadata. Each lane remains monophonic. Use New Sample to Instrument when you need an independent extracted sample rather than a shared recording with markers.

## What should be here

| Documentation still to add |
| --- |
| An annotated type-specific setup and a playback check using the same source sample. |

## Evidence and verification

Repository sources used for this page:

- `docs/audio-playback.md`
- `docs/sample-loader.md`
- `src/core/audio/Synth/_INST/InstDefinition.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# SINGLE sample mode

[Home](Home) · [Section index](instruments--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

SINGLE plays one prepared sample reference. Use it for a kick, a sustained recording, a one-shot or a loop whose whole active region belongs to one instrument.

## Set it up

1. Open INST from an audio instrument reference in Phrase.
2. Set TYPE to SINGLE and choose SAMPLE with A.
3. Preview a usable WAV with Start and assign it with A.
4. Set the playback region and pitch; begin with FWD and a nonzero DRY level.
5. Return to Phrase, enter the instrument ID and trigger a note.

FWD traverses the active region forwards. REV traverses it backwards once. PING repeatedly reverses at its boundaries. LOOP repeats the configured loop region. Loop endpoints and sample selection endpoints are independent in Sample Edit. Forward loops with release material after the loop can leave at the next boundary on OFF; CUT stops immediately.

## Pitch, voices and editing

Each tracker lane has one sample voice. A new trigger replaces the previous sample and its release tail on that lane. The same definition can sound on multiple lanes without sharing their playheads. Instrument tuning, note pitch, scale, Table and FX pitch combine in playback. Empty tracker rows preserve a sustaining note until an event or boundary ends it.

External WAV references are relative to the library. Saving a project does not automatically embed them. PACK is an explicit instrument-writing operation. If EDIT is unavailable, check that the slot contains a usable decoded sample.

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

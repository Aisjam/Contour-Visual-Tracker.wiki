# KIT sample mode

[Home](Home) · [Section index](instruments--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**The generic INST KIT type is not implemented by the current sample backend.** It is distinct from the playable DRUM-family synthesizers and Drum Seven PCM banks.

For a playable PCM kit, use Drum Seven and its explicitly mapped sixteen slots, or use a sliced sample where appropriate. For separate sample tracks, assign SINGLE instruments directly. A sample list under KIT does not imply that pitches dispatch to those slots.

Changing the type retains assignments. Sample import, resource limits and saving can still work as authoring operations; none of those operations proves runtime KIT playback. The individual drum synth pages document their actual MIDI maps and choke behaviour.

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

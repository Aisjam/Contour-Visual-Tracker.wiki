# ROUND sample mode

[Home](Home) · [Section index](instruments--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Authoring is present; current sample-backend playback is unsupported.** Do not build a round-robin tutorial on the assumption that successive notes will rotate these slots.

INST can expose a multi-sample SAMPLES list and ADD SAMPLES while capacity remains. Switching instrument types retains existing assignments. The sample-resource/slot bounds are storage capacities, not proof that this type has a runtime selector.

To obtain working varied hits now, create separate supported SINGLE instruments and alternate their instrument references in Phrase, or use an appropriate drum synth. This is explicit sequencing, not automatic round robin. Preserve a copy before changing a multi-slot definition to a supported mode; retained slots can become hidden by the new layout.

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

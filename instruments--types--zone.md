# ZONE sample mode

[Home](Home) · [Section index](instruments--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Authoring is present; current sample-backend playback is unsupported.** The visible type and sample list do not establish key-zone or velocity-zone dispatch.

INST can retain several sample references, but assigning them here does not guarantee that note ranges select them. For a working arrangement, use separate SINGLE instruments and explicitly choose their IDs on the desired notes. Synth/sample definitions and tracker events remain separate: changing a note alone does not create a zone map.

Missing/unusable slots should not be treated as playable. Save a copy of existing multi-slot definitions before converting their type, because source assignments are retained even when the new UI displays fewer rows.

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

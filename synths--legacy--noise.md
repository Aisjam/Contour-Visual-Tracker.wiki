# NOISE

[Home](Home) · [Section index](synths--legacy--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Legacy model 6 (decimal).** Hidden from normal creation/swap selection. Load an existing compatible CTS/project and open its assigned synth to edit it; cancelling Swap preserves the old engine.

## Sound architecture

Deterministic white, approximate pink, NES long/short taps, periodic, held and quantized digital noise

**Limits:** Pink is a lightweight spectral approximation; clock capped at 64 updates/sample

## Editing and audition

1. Save a copy of the loaded project before changing the patch.
2. Open Synth Edit from its managed synth assignment.
3. Trigger a note in Phrase and edit one parameter at a time with A+directions.
4. Use the output controls to compare levels; use OFF/CUT to compare release behaviour.
5. Save CTS for the patch and CTP for the complete arrangement.

## Shared legacy parameter register

This is the shared host register, not a claim that every control affects this model. Controls unrelated to the selected oscillator or its prepared resources can be inert. Existing patches can also contain configuration fields not exposed as these fifteen controls.

| Stored ID | Label | Range (decimal) | Display unit |
| --- | --- | --- | --- |
| 1 | WAVE | 0–11 | model-dependent |
| 2 | SHAPE | 0–255 | % |
| 3 | POSITION | 0–255 | % |
| 4 | RATIO | 0–255 | X |
| 5 | INDEX | 0–255 | model-dependent |
| 6 | FEEDBACK | 0–255 | % |
| 7 | DETUNE | 0–255 | CENT |
| 8 | CLOCK | 0–255 | HZ |
| 9 | GRAIN SIZE | 0–255 | SEC |
| 10 | DENSITY | 0–255 | HZ |
| 11 | FOLD | 0–255 | model-dependent |
| 12 | QUALITY | 0–2 | model-dependent |
| 13 | AMPLITUDE | 0–255 | % |
| 14 | PHASE | 0–255 | CYCLE |
| 15 | MORPH | 0–255 | % |

## Modulation and compatibility

Generic oscillator models no longer execute the former generic M1–M4 modulators/routes. Existing saved fields round-trip but do not produce that old modulation. Primary matrix FX, Table pitch/gain/pan and normal host note ramps remain available. WAVE/GRAIN need prepared external resources. BUZZ LEGACY does not become the new BUZZ when loaded.

## What should be here

| Documentation still to add |
| --- |
| A preserved legacy CTS example and a model-specific audit of which generic register controls are active; a listening comparison against its original saved version. |

## Evidence and verification

Repository sources used for this page:

- `docs/oscillators.md`
- `src/core/audio/osc/OscillatorTypes.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

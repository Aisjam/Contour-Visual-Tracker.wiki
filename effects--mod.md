# MOD

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

The legacy chorus bus retained for old projects.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **MOD** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| RATE | Legacy rate control | Moves the short-delay modulation. |
| DEPTH | Legacy depth control | Changes delay modulation excursion. |
| MIX | Legacy wet-return control | Sets contribution of this processed return. |

## First exercise

Use a sustained mono note, a low send and moderate depth. Compare the stereo return while keeping dry routing fixed. Choose MULTI MOD if you need explicit flanger/phaser/vibrato selection.

## Signal and lifecycle

MOD preserves its original RATE/DEPTH/MIX layout. Its raw control values are not interchangeable with MULTI MOD’s four-parameter encoding.

The bus is shared by every source sending into it. MASTER returns wet output to the master; NEXT forwards it to the following bus; BOTH does both. SB4 is always MASTER. OFF/bypass retains settings and stops accepting new input; existing tails may continue. Saved parameters do not preserve live delay/loop histories. Multiple full-level returns can increase the summed level.

[Master processing](effects--master) · [Routing and temporary performance sends](effects--routing)

## What should be here

| Documentation still to add |
| --- |
| A labelled effect panel, a matched-level dry/wet audio example and a small downloadable preset. |

## Evidence and verification

Repository sources used for this page:

- `docs/effects.md`
- `docs/effects-library.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

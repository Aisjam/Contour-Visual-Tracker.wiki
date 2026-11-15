# MULTI MOD

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Chorus, flanger, phaser or vibrato in one shared slot.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **MULTI MOD** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| ALGO | Chorus / flanger / phaser / vibrato | Only the selected algorithm runs. |
| RATE | 0.01–20 Hz, logarithmic | Free modulation frequency. |
| DEPTH | 0–100 | Modulation amount. |
| CHARACTER | Algorithm-dependent | Chorus spread; flanger −90…+90% feedback; phaser 2/4/6/8/12 stages; vibrato sine/triangle/smoothed random. |
| SYNC / DIV | FREE / BPM and division | Tempo-derived frequency, not phase-locking. |

## First exercise

Start with chorus on a held note. Keep RATE/DEPTH fixed while comparing algorithms, then adjust CHARACTER for each. A character change can be a discrete choice rather than a fine numeric step.

## Signal and lifecycle

Algorithm/stage/shape changes fade through silence before resetting history. The Character field is shared and clamps to the selected algorithm’s range; it is not a separate saved value per sub-algorithm. Vibrato has no internal dry path.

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

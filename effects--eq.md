# EQ

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A low shelf, swept mid peak and high shelf.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **EQ** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| LOW | −18 to +18 dB, 0.5 dB steps | 150 Hz low shelf. |
| MID | −18 to +18 dB, 0.5 dB steps | Peaking-band gain. |
| MID FREQ | 100–10000 Hz, logarithmic | Peaking centre; Q=1/√2. |
| HIGH | −18 to +18 dB, 0.5 dB steps | 6 kHz high shelf. |

## First exercise

Begin with neutral gains, then cut one band before adding boosts. When used as a send, neutral EQ produces a processed copy in addition to any dry routing; reduce DRY if you want it as the complete path.

## Signal and lifecycle

Gains/frequency smooth and coefficients update every sixteen samples. Neutral gains give unity. Stored gain codes 0–72 map to half-dB steps; code 36 is neutral.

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

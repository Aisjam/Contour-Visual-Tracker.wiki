# Tremolo

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Stereo amplitude modulation.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **TREMOLO** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| RATE | 0.01–30 Hz, logarithmic | Free amplitude-modulation rate. |
| DEPTH | 0–100 | Zero gives unity; increasing depth adds level movement. |
| SHAPE | Sine / triangle / square | Square edges are smoothed. |
| PHASE | 0–180 degrees | Difference between left/right envelopes. |
| SYNC / DIV | FREE / BPM and division | Tempo-derived rate. |

## First exercise

Try a held sound with sine shape and moderate depth. Compare phase 0 and 180 degrees in stereo. Use BPM mode for musical rate, but do not assume beat-phase alignment.

## Signal and lifecycle

Independent smoothed stereo envelopes use the existing LFO shapes. Changing tempo changes frequency; synchronised rate does not promise a reset at every beat.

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

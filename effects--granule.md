# Granule

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A live buffer effect that reads one windowed grain at a time.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **GRANULE** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| SIZE | 5–500 ms | Duration of one grain. |
| PITCH | −24 to +24 semitones | Pitch shift; stored 0–48 with centre 24. |
| POSITION | 0–100 | Capture-buffer read position. |
| SPEED | 0.25–16×, logarithmic | Independent grain-trigger clock relative to 4 Hz. |
| SYNC / DIV | FREE / BPM and division | Optional tempo-derived trigger rate. |

## First exercise

Send a sustained or repeated sound into the bus. Start near 50 ms and neutral pitch, then move position and pitch separately. If a higher speed does not increase density, shorten SIZE.

## Signal and lifecycle

Records two seconds at supported rates up to 192 kHz. It uses one forward grain with a Hann window, not an overlapping cloud. Busy grains skip trigger slots so SIZE is preserved. Settings latch at grain boundaries.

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

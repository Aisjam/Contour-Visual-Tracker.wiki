# Delay

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A stereo delay with millisecond or musical time.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **DELAY** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| MODE | BEATS / MS | Switches timing units while retaining both settings. |
| TIME | 1–2000 ms or musical division | BEATS is measured in quarter-note beats, including dotted and triplet choices. |
| FDBK | 0–95% | Returned delayed signal fed back into the line. |
| TONE | 0–100 | Feedback low-pass character, dark to bright. |
| WIDTH | 0–100 | Offsets right delay by up to 30 ms. |
| MIX | 0–100 | Wet-return amount. |

## First exercise

At 120 BPM choose 1 beat for 500 ms, 1D for 750 ms or 1T for about 333 ms. Start with low feedback and send; compare one division at a time.

## Signal and lifecycle

Time changes are smoothed. Delay history has fixed capacity; extreme beat intervals at high sample rates saturate at that capacity. TONE maps quadratically from 200 Hz to 20 kHz, capped by device rate.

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

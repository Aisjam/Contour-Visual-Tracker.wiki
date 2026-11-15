# Looper

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

A runtime capture/overdub loop on a shared effect bus.

## Connect it

1. From Song, Select+Down opens Mixer; Select+Down again opens Effects.
2. Select one of SB1–SB4, assign **LOOPER** and enable it.
3. In INST or Synth Edit, raise the matching send. Keep or reduce DRY according to the desired parallel balance.
4. Start a known phrase, then change one effect control at a time. A+Left/Right makes fine edits; A+Up/Down makes coarse edits except on enumerated choices.

## Controls

| Control | Range | Meaning |
| --- | --- | --- |
| LENGTH | 1/64, 1/32, 1/16, 1/8, 1/4, 1/2, 1, 2, 4, 8 bars | Latched when capture begins. |
| SPEED | 0.25–4×, logarithmic | Playback rate. |
| DIRECTION | Forward / reverse | Reverses while preserving position. |
| RETENTION | 0–100 | Old loop retained during overdub; 0 replaces, 100 retains. |

## First exercise

Start transport and enable the bus. On its action row hold A+Left to capture, A+Right to play, A+Up to overdub or A+Down to clear. QUEUED acknowledges the request, not measured recording completion. Capture monitors input and automatically becomes playback after the chosen length.

## Signal and lifecycle

Pause freezes; Stop clears. Recorded audio and actions are not saved into CTP/CTL or TEMP. Capacity is 3,072,000 stereo frames; longer requested loops clamp. Clear fades the return before reset. Fractional overdubbing is lightweight and can skip/revisit cells.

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

# Preset banks and CTS workflow

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Each audio synth and VIS instrument has an independent 00-1F working bank. Slot 00 remains its permanent default. Empty slots ignore PRE. Legacy audio patches 20-FF remain readable/playable with immediate PRE.

## Controller workflow

Synth: Y > More > Preset > Preset Bank, or the existing Morph tool. VIS: Y > PA1 > X > Preset Bank. Select a row to select, load, save, copy, paste, rename, clear or initialise from 00. Loading opens the existing browser, then asks for a destination; populated slots require replacement confirmation. Editing affects the selected working slot. Clearing an active nonzero slot returns selection to 00. Bank edits use project history.

Synth Save CTS overwrites Synths/<synth model>/S{id}.cts from slot 00. Bank Save CTS exports the chosen slot to an unused Synths/<synth model>/SYNTH-N.cts. Model folders use the synth catalogue names, for example Drum Seven, Opal-2 and PZAR, and are created on save. LOAD CTS starts in that model folder (or the nearest existing parent); parent navigation retains access to older loose CTS files and other user folders. Existing files are not moved. VIS Save New CTV exports the active configuration to Visualiser/VIS-N.ctv. Loaded configurations are independent of source files.

## PRE timing and ownership

No existing M8 preset-interpolation opcode was present. The agreed contract uses PRE with a per-instrument MORPH TICKS setting (0-255). Zero switches immediately; nonzero transitions from the current runtime mixture to the requested slot over musical ticks. A second PRE captures the current mixture before retargeting. Tracker matrix overrides retain priority over preset values.

Compatible held audio notes update at the existing 32-sample control interval without restarting phase or envelope progress. Release tails retain their last numeric settings. Scratch storage is allocated with the synth; the callback copies fixed numeric fields only and borrows prepared resources. Source presets remain immutable. Different models do not morph existing voices.

Continuous matrix parameters use descriptor semantics (logarithmic panel values already encode their physical mapping). Additional positive frequency/time fields interpolate logarithmically, angular phase uses shortest wrap, and normalized parameters/opacity/transforms interpolate linearly. Integer fields round. Structural values, waveform/mode enums, themes, seeds and resources use the highest-weight slot; lower slot ID breaks ties. Different visual algorithm/effect identities do not blend unrelated controls. Theme palettes and generated LSD wave banks remain structural resources.

VIS receives coherent per-lane weights through MusicPublication. Numerical changes retain the visual engine; algorithm/seed changes follow its existing lifecycle. Track routing, global visual settings and mute/solo remain outside the bank.

Transport starts/jumps use sparse authored instrument/PRE checkpoints prepared outside audio. Seeking into an authored PRE transition restores its elapsed mixture. Offline playback uses the same PlaybackEngine. Checkpoints follow authored row order; dynamically generated PRE through REP/RND and control-flow/groove-dependent history are not replayed by this initial checkpoint implementation.

## Persistence

CTS stays v5 with existing readers. CTV outer v2 stores State v4 followed by opacity and blend; outer v1 loads with opacity 1 and Normal blend. Global/draft State-only saves retain outer v1. No extension or alternative format was introduced.

CTP/CTL v49 adds required chunk 29, schema 1. Audio patches and VIS slot 00 remain in their existing chunks. Chunk 29 contains names, selections, durations and VIS slots 01-1F. Older projects default to selected 00, immediate transitions and unnamed slots. CTST remains audio-only and includes bank metadata. Source preset files are unnecessary after loading.

Creative.Project.v1 retains frozen v42 encoding. Nondefault active audio selection or morph duration is explicitly unsupported by that publication schema rather than silently omitted from musical identity. Existing known-answer hashes remain unchanged.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/preset-banks.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

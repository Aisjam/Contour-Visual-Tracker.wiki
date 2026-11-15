# Drum Seven

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Current synth model 26 (decimal).** Create it in Synths with A on an empty cell, choose **Drum Seven**, then enter Synth Edit. Existing projects can also reach it from a Phrase synth reference.

D-pad selects a control. Hold A with Left/Right for a fine edit or Up/Down for a coarse edit. Double-A restores a supported control default. Output GAIN/PAN/DRY/SB1–SB4 belongs to the shared output section. Save the project for allocation and arrangement; export CTS for a reusable patch.

## First sound

Open CONFIG / FACTORY and choose a populated bank. Trigger MIDI 60–75 to audit every slot. An empty bank is silent; use NEW / EDIT SLOTS and import/assign WAVs if needed. Start with PCM CLK at its centre and compare HOLD, LINEAR and CLEAN before adding bit reduction or drive. Keep the bank’s sample dependencies with your saved content.

These are suggested starting exercises derived from the controls, not newly auditioned factory presets. [Shared synth workflow](synths--index) explains allocation and saving.

## Default parameter values

Defaults below are **decimal**, followed by their hexadecimal byte. These are stored controls, not physical units. The model-specific mapping below defines seconds, hertz, ratios and enumerations.

| Matrix | Tracker FX | Control | Default decimal / hex | Meaning |
| --- | --- | --- | --- | --- |
| PA1 | P1A | PCM CLK | 128 / `80` | See parameter mapping below. |
| PA2 | P1B | BIT DEP | 8 / `08` | See parameter mapping below. |
| PA3 | P1C | ALIAS | 0 / `00` | See parameter mapping below. |
| PA4 | P1D | DAC | 64 / `40` | See parameter mapping below. |
| PB1 | P2A | BD TUNE | 128 / `80` | See parameter mapping below. |
| PB2 | P2B | BD DEC | 128 / `80` | See parameter mapping below. |
| PB3 | P2C | SD TUNE | 128 / `80` | See parameter mapping below. |
| PB4 | P2D | SD DEC | 128 / `80` | See parameter mapping below. |
| PC1 | P3A | TOM TUNE | 128 / `80` | See parameter mapping below. |
| PC2 | P3B | TOM DEC | 128 / `80` | See parameter mapping below. |
| PC3 | P3C | HAT DEC | 128 / `80` | See parameter mapping below. |
| PC4 | P3D | CY DEC | 128 / `80` | See parameter mapping below. |
| PD1 | P4A | TONE | 255 / `FF` | See parameter mapping below. |
| PD2 | P4B | TRANS | 0 / `00` | See parameter mapping below. |
| PD3 | P4C | ACCENT | 128 / `80` | See parameter mapping below. |
| PD4 | P4D | DRIVE | 0 / `00` | See parameter mapping below. |


## Model reference

Drum Seven has sixteen PCM slots and sixteen named banks **0–9, A–F**.
Bank IDs are stable document keys; renaming does not change the sound referenced
by a project. The default MIDI 60–75 mapping is Kick 1/2, Snare 1/2, Low/Mid/High
Tom, Rimshot, Cowbell, Clap, Tambourine, Closed/Open Hat, Crash, Ride and User.

## Controller workflow

Create Drum Seven in Synths, enter Synth Edit, then use **Y > MORE >
CONFIG / FACTORY**. A chooses a bank immediately; empty banks are silent.
NEW / EDIT SLOTS creates a bank if necessary. Bank tools support rename,
duplicate to an empty ID, WAV/folder import, bank import/export, reset and delete.
Reset, delete, clear and replacement import use the existing confirmation dialog.
They never delete original sample files. Patch changes use synth undo transactions.

Slot tools offer preview, replace, clear, label, MIDI note, source bit depth,
nominal clock, pitch offset, gain, attack, decay, choke group and gated/one-shot
mode. A 727 bank can therefore use its own percussion labels and note map.

The browser starts at the configured content root. Select multiple WAVs, or use
folder import and press Start inside the kit folder. The review shows original
filename, proposed voice, destination filename and bank. A corrects an assignment.
Unknown or ambiguous filenames and conflicting slot assignments block import.
Unlisted slots stay unchanged. Imports validate the complete selection, copy to
a new Synths/Drum Seven/Banks/<hex-ID>/Import<N>/ directory, validate the copies,
and then commit assignments. Originals are never moved or renamed.

Export produces a uniquely named ZIP containing bank.d7b and PCM/*.wav.
Import supports unencrypted **ZIP method 0** archives emitted by Contour, with
CRC/length/path validation; compressed and ZIP64 files are rejected. Standalone
D7B imports use content-root-relative references. The archive importer never uses
an archive entry name directly as a filesystem extraction destination.

LOAD CTS now uses the existing file browser, allowing named presets to load
without renaming them to S0.cts.

## Parameters and DSP

| Panel | Name | Behavior |
| --- | --- | --- |
| PA1 | PCM CLK | Roughly 0.25–4x playback-clock multiplier; byte 128 = 1x. |
| PA2 | BIT DEP | 4–16 signed PCM bits, default 8. Slot depth offsets this: a 6-bit slot stays two bits lower. |
| PA3 | ALIAS | HOLD, LINEAR, CLEAN. |
| PA4 | DAC | Reconstruction filtering and DC-correction blend. |
| PB1 / PB2 | BD TUNE / BD DEC | Kick tuning and independent decay multiplier. |
| PB3 / PB4 | SD TUNE / SD DEC | Snare tuning and decay. |
| PC1 / PC2 | TOM TUNE / TOM DEC | Tom tuning and decay. |
| PC3 / PC4 | HAT DEC / CY DEC | Hat and cymbal decay. |
| PD1 | TONE | Reconstruction brightness. |
| PD2 | TRANS | Initial transient emphasis. |
| PD3 | ACCENT | Velocity response. |
| PD4 | DRIVE | Saturation. |

All sixteen controls use the existing PA1–PD4 editor and P1A–P4D tracker addresses.
Bank selection is a separate property; no FX opcode is changed. Existing tracker
preset selection can choose presets holding different banks. Table pitch/gain/pan
continue through the host. Generic M1–M4 routes are not newly added to this model.

HOLD samples a virtual PCM grid at the slot's nominal rate (default 25 kHz).
LINEAR interpolates the quantized clock samples. CLEAN uses a prepared 16-tap,
128-phase FIR with downsampling cutoff bands and bypasses vintage quantization,
reconstruction coloration and DC correction. It is a finite FIR, not an ideal
brick-wall filter. Clean comparison also requires neutral tuning, gain, clock,
drive, transient and envelopes.

One synth allocation contains sixteen hit slots, with at most one active hit per kit slot. A repeat replaces that slot immediately, including across bank switches. Quietest envelope times
gain wins stealing, with array-order ties. Default closed hat chokes open hats
over 2 ms. One-shots ignore OFF; CUT clears them. Custom choke groups are
exclusive, except the default open-hat slot does not initiate a choke.

Decay never changes playback increment. Slot decay 0 preserves a recording's
envelope at neutral/longer settings; shortening attenuates it. Positive slot decay
adds an adjustable exponential envelope. Decay cannot extend a recording beyond
EOF. Raw PCM and recorded analogue output should use different settings to avoid
double coloration.

Audio borrows immutable buffers. Each hit retains its old prepared bank through
a switch; new notes use the new bank. Existing device retirement queries keep old
banks alive and reclaim them outside audio. Live switches follow Contour's
existing musical-tick snapshot adoption, not a second publication protocol.
Only selected banks are decoded, with the existing 16 MiB sample budget.

## Persistence

CTS v4 and CTP/CTL v40 add a conditional model-26 tail after the existing
oscillator payload. All prior model/FX IDs retain their meaning. Previously
supported schemas remain readable; model 26 is rejected in older containers.

The program is selected uint8, bank-count uint8, then each bank's stable uint8
ID, name/licence/attribution strings and sixteen slots. A slot stores path/label
strings; float32 clock, pitch, gain, attack and decay; uint8 note, bits and choke;
and boolean gated. Counts, IDs, unique notes, finite bounded values and relative
paths are validated before replacing the destination. The project owns a copy of
bank configuration; editing a library cannot silently change a saved project.

D7B v1 is D7B-zero, uint16 version 1 and the same program encoding. It references
WAVs rather than embedding PCM. Bank ZIPs gather the dependencies. Existing
project packing is INST-specific; this change does not claim CTP embeds synth
PCM or invent a whole-project packed/gathered workflow.

## Local 707 and 727 import

The user supplied 707 From Mars and 727 From Mars folders on D:. Their clean
folders contain fifteen mapped voices each, all **44.1 kHz, 24-bit mono**.
The originals are untouched. Copies and manifests are installed in private
Contour user content, outside the source tree:

- Bank 0: 707, with the classic fifteen-voice mapping.
- Bank 2: 727, with bongo/conga/timbale/agogo/cabasa/maracas/whistle/quijada/
  star-chime labels; the 707-specific default choke assignments are cleared.
- Slot 16 is unassigned in both banks.
- Banks 1 and 3–F are empty custom-kit banks (sixteen banks total, 0–F).

Load **FROM MARS 707+727.cts** through **Y > MORE > PRESET > LOAD CTS**.
New imports save this preset under `Synths/Drum Seven/`; older imports remain
in `Synths/` and are accessible by navigating to the parent folder.
It defaults to CLEAN playback because these are recordings, not verified ROM
dumps. Single-bank manifests are under Synths/Drum Seven/.

ContourDrumSevenImport CONTENT_ROOT MAPPING.tsv PRESET_NAME reproduces an
explicit reviewed mapping: hex bank, name, one-based slot, slot label, absolute
source path. Absolute paths exist only in the import mapping; presets store
relative dependencies. No library audio is added to Asset/ or source distribution.
Redistribution permission and historical circuit calibration are not asserted.

## What should be here

| Documentation still to add |
| --- |
| A labelled panel image, a short audio example for the first sound, and a verified CTS download. Preserve physical units and distinguish default byte values from audible measurements. |

## Evidence and verification

Repository sources used for this page:

- `docs/drum-seven.md`
- `src/core/audio/Synth/Drum Seven/Definition.hpp`
- `src/core/audio/osc/SynthControls.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

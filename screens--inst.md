# INST

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Prepare one reusable sample sound. On SAMPLE press A, browse to a WAV and preview it with Start. Select it, use SINGLE, and check pitch, playback region, DRY and gain. Return to Phrase and assign this instrument ID to a note. Reusing the ID reuses the same definition; use a separate definition for independent settings.

## Screen controls and behaviour

INST defines a sample instrument: which recording it uses, how much plays, its pitch, filter, table and output sends. Think of it as preparing a reusable sound. Editing that definition can change every note that refers to it.

Enter from Phrase with Select+Right for an audio instrument. Select+Left returns, Right opens Table, Up opens INST EXT and Down opens Synths. A visual reference routes to VIS instead.

| Control | Result |
| --- | --- |
| Up/Down | Move through fields in the current panel column |
| Left/Right | Move between parameter columns, or sample / EDIT / DEGRADE buttons |
| A on NAME | Open naming keyboard |
| A on TAG | Open tag/colour picker |
| A on SAMPLE | Open WAV browser |
| A on EDIT or DEGRADE | Open the selected usable sample's editor or conversion overlay |
| A on PACK | Ask to bake/pack samples and write the instrument file |
| A + Left/Right | Fine numeric edit |
| A + Up/Down | Coarse numeric edit, normally sixteen stored units |
| A + direction on TYPE, PLAY or FILTER | Step choices |
| A + direction on TABLE ON | Positive direction enables, negative disables; needs an assigned Table |
| B + Right/Up on a supported macro field | Next assignment axis |
| B + Left/Down on a supported macro field | Previous assignment axis |
| Macro button + A | Shared axis/depth assignment |
| L1/R1 alone | No instrument-selection action in current INST |

The B+direction axis shortcut uses the selected macro identity, defaulting to L2. It replaces that identity's axis assignments on the field; the shared macro+A editor changes an individual axis. PAN uses a signed percentage range in the current editor. Older documents that call it -64 to +64 are stale.

### Sample browser and naming

Start previews a highlighted usable WAV at original pitch. A selects in single-file mode; in multiple mode it toggles membership and Select+Start assigns the selection. Up/Down browses, B returns up folders/closes at root and Y refreshes. Select+B anchors/completes a range where multi-selection is available. Closing the browser stops its preview.

A on NAME opens the keyboard; Start also submits this particular name dialog. B backspaces. The tag dialog instead uses B to apply and Select to cancel.

### Packing and sample limitations

PACK asks before writing/replacing Instruments/XX.cti and baking degradation into embedded PCM; source WAVs are preserved. Choose the displayed button with D-pad and confirm with A, or B to cancel. A missing/unusable sample cannot open EDIT.

The TYPE selector can expose authored modes that the audio backend does not play. The documented sample backend supports SINGLE and SLICE; ROUND, ZONE and KIT must not be treated as working playback modes merely because a label exists.

### Sample Edit overlay

Sample Edit is where you trim, loop, slice and process the recording. The selection is the area you are working on; loop markers are a separate pair. Moving one does not automatically redefine the other.

| Control | Result |
| --- | --- |
| D-pad | Move between fields and buttons |
| A + Left/Right on marker positions | Move by one millisecond |
| A + Up/Down on marker positions | Move by ten milliseconds |
| L2 + A + direction | Frame precision: one horizontally, ten vertically |
| Left/right stick X | Move selection start/end; LOOP POS focus moves loop endpoints |
| R2 + sticks | Move loop start/end |
| L1/R1 | Zoom out/in |
| L2 + L1/R1 | Scroll waveform |
| X | Select the whole sample |
| Start | Audition selected area with current conversion settings |
| Select + Start | Stop sample audition |
| Select + Y / Select + R2 + Y | Undo/redo available sample edits |
| Y | Open sample action radial |
| Direction, release Y / A while radial is open | Execute selected radial action |
| B while radial is open | Cancel radial |
| B on main editor | Close; ask before discarding unsaved work |

This radial differs from the Song/Synth radial: A can activate and B can cancel it. It offers Process, Overwrite, New Sample, Pack/Unpack, New Sample to Instrument, Revert, Undo and Stop.

**Processes:** Left/Right chooses EDIT, LEVEL, TIME / SLICE or EFFECTS; Up/Down chooses a processor. Holy Trinity instantly runs Trim Silence, Depop and Normalise with one Undo. Crop and Remove DC are also immediate. Other processors show up to four values and APPLY: Up/Down selects, A+Left/Right makes fine changes, A+Up/Down makes coarse changes. Start previews without committing; A on APPLY commits; B cancels. Stretch offers Time/Beat and Legacy/Smooth. Loop Crossfade can find sustain points and smooth wrap, entry and release; forward loops with trailing audio exit at the next boundary on note-off. Slice creation remains whole-sample; other processing uses the selected region.

**Even Slice and Auto Slice:** Up/Down chooses values or buttons; Left/Right changes a value or chooses a button; L2 changes by ten; A advances from a value or activates Confirm/Cancel; B discards preview. Confirm changes draft slice markers and enables Slice mode. It does not itself save the source file.

**Degrade:** Up/Down chooses the ON/OFF or format controls; Left/Right selects RATE, BITS or CHANNEL; A toggles/opens the dropdown. Up/Down chooses, A commits and B cancels the dropdown. B returns to Sample Edit; when opened directly from INST as a degrader-only editor, B saves changed settings and closes.

**Save choices:** SAVE commits instrument/sample metadata. NEW SAMPLE writes a new WAV; OVERWRITE asks before replacing an external WAV; NEW SAMPLE TO INSTRUMENT extracts to an independent sound. Processed PCM must be committed through New Sample or Overwrite before saving markers against it. Changed external slice cues require a separate confirmation. PACK/UNPACK and REVERT also have explicit confirmation flows.

## What should be here

| Documentation still to add |
| --- |
| An annotated INST screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_SOUNDS.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

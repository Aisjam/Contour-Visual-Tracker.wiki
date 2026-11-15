# Spectrum factory collection

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Spectrum supplies **16 named CTS files for each of the 16 current synth-picker
models** (256 total). Legacy oscillator models hidden from the picker are not
part of this collection. Files live under `Synths/<model>/SP01 Name.cts` through
`SP16 Name.cts`; these numbers are file ordering, not preset-bank slot IDs.

Use **Synth Edit > Y > More > Preset > Load CTS**, select a file, then choose a
working-bank slot. The guide included with the collection lists each sound's
intended use and an audition pitch. Melodic banks cover bass, lead, keys,
plucks, sustained textures and effects as appropriate to the engine. Drum
banks cover dry, tight, deep, bright, dusty, long, soft and aggressive kits.
Opal-2 incorporates its authored 16 factory colours; PZAR incorporates its
twelve factory patches plus four additional designs. No project or runtime
default is changed by installing the files.

Drum Seven includes an original synthesized sixteen-voice PCM kit under
`Samples/Spectrum/Drum Seven/`. Its CTS files share these recordings. Drum Nine
uses its existing fixed four paths under `Samples/Drum Nine/`; the collection
includes original synthesized fallback hats and cymbals. Preserve existing
Drum Nine recordings when installing; those recordings will affect its sound.
There are no private sample-library recordings or hardware ROM dumps in the pack.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/spectrum-presets.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

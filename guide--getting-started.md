# Getting started

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Launch Contour with its accompanying runtime assets. Normal launches open Song with an empty or resumed document; demonstration arrangements belong to explicit snapshot modes. New projects enable twelve lanes. Older projects retain their saved lane count; Song's tools offer **ENABLE 12 LANES** when applicable.

The normal user library is `data` beside the executable. It contains Projects, Samples, Instruments, Synths, Visualiser, Artwork, Glyphs, Fonts, Themes, Scales, Presets, Exports, Received, Send and System. An explicit content-root setting overrides the normal location. Bundled `assets` are separate from your working library. First launch can display **PREPARING YOUR LIBRARY** while older content is copied into the current layout.

### Make a first sample phrase

This is a source-based walkthrough to try on the current build; a recorded end-to-end example is still needed.

1. In an empty Song cell, tap **A twice within 300 ms** to allocate an empty Chain.
2. Hold **Select**, press **Right**, then release Select to enter Chain.
3. On a Phrase ID field, double-tap **A** to allocate an empty Phrase.
4. Use **Select + Right** to enter Roll, then again to enter Phrase.
5. On the first NOTE cell, press **A** to insert the remembered note. Move to INST and use **A + directions** to choose an audio instrument, such as `00`.
6. Use **Select + Right** to open INST. On SAMPLE, press **A**, choose a WAV and assign it. **Start** auditions a usable file in this browser. Begin with the supported **SINGLE** instrument type.
7. Return to Phrase with **Select + Left**. Add notes on other steps. **A + Left/Right** changes pitch by a semitone; **A + Up/Down** changes it by an octave.
8. Press **Start** to play the Phrase. Press it again to pause. **L2 + R2 + Start** explicitly stops.
9. Navigate back through Roll and Chain to Song, then **Select + Up** to Project. Choose Save and complete the filename and any overwrite confirmation.

Check that the Phrase produces sound and that Project Save creates a `.ctp`. If it is silent, check the sample assignment, instrument reference, velocity, mute state and output routing before adding more material.

## What should be here

| Documentation still to add |
| --- |
| A current-build illustrated walkthrough with visible button order and the expected result. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_COMMON.md`
- `CONTROLS.md`
- `docs/user-library.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

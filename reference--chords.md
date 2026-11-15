# Chord voicing and arpeggiation

[Home](Home) · [Section index](reference--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

CRD + ARP starts a timed chord arpeggio. ARC is optional: its default is one
tick per note, Up. CRD + ARC also works, using the original chord with no Colour.
CRD alone still plays the chord simultaneously. Commands may occupy any of the
three FX slots; CRD/INV/SPR/ARC latch on the track, while ARP belongs to its note.

```text
00 C-4 CRD10 ARP00 -----   C4 E4 G4, one note each tick
01 --- ----- ----- -----  Continue
02 --- ----- ARC21 -----  Restart downward: G4 E4 C4, two ticks each
03 D-4 ----- ARP20 -----  D major, original plus two upward octaves
04 --- OFF02 ----- -----  Release after two ticks; no more arp triggers
```

The CRD value cell displays MAJ for `10`. Left/Right and Up/Down retain the
existing chord editing controls. ARP and ARC retain two hexadecimal digits.
The inspector identifies Octaves/Colour and the selected ARC rate/pattern.

## ARP XY

X expands the chord after INV and SPR. `0` is the original voicing; `1–7`
add one through seven upward octaves; `8–F` add one through eight downward
octaves. Invalid MIDI pitches are excluded individually, and duplicates removed.
The fixed collection holds at most 54 pitches. No stored chord is modified.

Y is Colour. `0` uses only the expanded chord; `1–2` add occasional repetitions;
`3–4` add octave substitutions; `5–6` add diatonic passing notes; `7–9` add
neighbours and more scale movement; `A–F` increasingly mix chromatic approaches
with the earlier techniques. Ornaments stay inside the collection's pitch range
and do not change the tick rate or number of gated voices. A failed ornament
choice falls back to the normal chord tone.

Diatonic choices use SCL or the selected project/SCA/SCG scale and key. With no
explicit scale, a minor third implies natural minor; otherwise major is used,
rooted on the triggering note. SED and the project/session seed initialise two
independent LCG streams for movement and Colour. Colour cannot perturb shuffle
order. Replaying with the same project seed and commands reproduces the result.

## ARC XY

X retains its original rate: `0` and `1` mean one tick, `2–F` mean 2–15 ticks.

| Y | Pattern |
| --- | --- |
| 0 | Up |
| 1 | Down |
| 2 | Up/Down, no repeated endpoints |
| 3 | Down/Up, no repeated endpoints |
| 4 | Random, repeats allowed |
| 5 | Random Walk, adjacent candidates with reflected boundaries |
| 6 | Shuffle, every candidate once per cycle |
| 7 | Pedal Top, highest note between ascending lower tones |
| 8 | Root Return, triggering root between ascending other tones |
| 9 | Outside In |
| A | Inside Out |
| B | Alternate lower and upper halves |
| C | Skip, stride two |
| D | Thirds, stride three |
| E | Up/Down with repeated endpoints |
| F | As Voiced, preserving INV/SPR and octave expansion order |

Skip and Thirds visit additional residue groups when stride and collection size
share a factor, so every candidate is reached. Root Return uses the original
root when present; otherwise the lowest candidate is its stable anchor.

## Ownership and preview

Playback caches candidates per track and sends each selected pitch through the
normal sample/synth note-on path. The preceding gated voice is released, with
its normal release tail; FX processor buffers are untouched. Every step retains
the logical note generation, so OFF/GAT/KIL and Table releases stop the owning
arpeggio. Sample exhaustion alone does not stop future arp steps. A new note or
RET restarts traversal. Chord, voicing, ARP, ARC, seed and scale writes rebuild
derived state and restart from the first pattern position. Empty rows do not.

ARC remains latched across notes, so a later note can arpeggiate its CRD without
another ARP. Without a latched ARC, a replacement note needs ARP again to start
timed traversal. CRD00 leaves chord mode. Playback reset clears all these latches.

Phrase draws one pitch path for the arpeggio, with the same traversal and Colour
code as playback. Note markers remain at their original pitches/times. Scanline
rendering caches candidate and random progress. The existing preview remains an
authored-event view: it does not simulate all probability, parameter-randomisation,
Table modulation or cross-track SCG execution. For reproducible random previews,
use an explicit project seed or SED; a project without a seed uses the existing
session seed in audio and a fixed preview seed.

Song, Chain and Phrase share PlaybackEngine. Tables retain their existing
interval ARP/ARC modulation, added to the selected note; they have no CRD/INV/SPR
dispatcher. This change does not add chord construction to Tables.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/chord-arpeggiation.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

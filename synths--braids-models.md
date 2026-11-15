# Braids model catalogue

[Home](Home) · [Section index](synths--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Both MACROBRAIDS and POLYBRAIDS use this model order. MODEL is a byte selector; IDs here are hexadecimal. TIMBRE and COLOR change meaning with the selected upstream model. The host filter/envelope/output controls still apply.

| ID | Model |
| --- | --- |
| `00` | CSAW |
| `01` | MORPH |
| `02` | SAW SQUARE |
| `03` | SINE TRI |
| `04` | BUZZ |
| `05` | SQUARE SUB |
| `06` | SAW SUB |
| `07` | SQUARE SYNC |
| `08` | SAW SYNC |
| `09` | TRIPLE SAW |
| `0A` | TRIPLE SQR |
| `0B` | TRIPLE TRI |
| `0C` | TRIPLE SINE |
| `0D` | RING MOD |
| `0E` | SAW SWARM |
| `0F` | SAW COMB |
| `10` | TOY |
| `11` | FILTER LP |
| `12` | FILTER PEAK |
| `13` | FILTER BP |
| `14` | FILTER HP |
| `15` | VOSIM |
| `16` | VOWEL |
| `17` | VOWEL FOF |
| `18` | HARMONICS |
| `19` | FM |
| `1A` | FEEDBACK FM |
| `1B` | CHAOTIC FM |
| `1C` | PLUCKED |
| `1D` | BOWED |
| `1E` | BLOWN |
| `1F` | FLUTED |
| `20` | BELL |
| `21` | STRUCK DRUM |
| `22` | KICK |
| `23` | CYMBAL |
| `24` | SNARE |
| `25` | WAVETABLES |
| `26` | WAVE MAP |
| `27` | WAVE LINE |
| `28` | WAVE CHORD |
| `29` | FILTER NOISE |
| `2A` | TWIN PEAKS |
| `2B` | CLOCK NOISE |
| `2C` | GRAIN CLOUD |
| `2D` | PARTICLES |
| `2E` | DIGITAL MOD |
| `2F` | QUESTION |

Start from a held note, choose one MODEL, then sweep TIMBRE and COLOR separately before adding modulation. Some percussion/excitation models respond most clearly to repeated triggers. Neither model count nor allocated voices is a handheld performance guarantee.

## What should be here

| Documentation still to add |
| --- |
| Per-model TIMBRE/COLOR explanations checked against the pinned Braids source, with matched audio examples. The selector catalogue is complete; those individual macro explanations remain editorial work. |

## Evidence and verification

Repository sources used for this page:

- `src/core/audio/Synth/microbraids/Definition.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

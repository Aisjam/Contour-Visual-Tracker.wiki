# Song structure and numbers

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

| Object | Meaning |
| --- | --- |
| Song | Chain assignments across lanes and positions `00–FE` |
| Chain | Sixteen slots holding Phrase references and transpose values |
| Phrase | Sixteen steps containing notes, instruments, velocity and three FX pairs |
| Roll | Another view of the same referenced Phrase data across lanes |
| Table | A separate sixteen-step modulation sequence assigned to an instrument or synth |

IDs and many values use hexadecimal: `0–9`, then `A–F`. `0F` is fifteen, `10` is sixteen, `FF` is 255. A blank `--` is not the same as zero. Audio instrument `00` is a valid reference; synths use `S0–SF`, and dedicated visuals use `V0–VF`.

References are shared. If two Song cells use Chain `02`, changing that Chain changes both uses. Copy/paste normally copies references. Clone makes a separate object; deep clone or deep paste also duplicates dependencies. Roll never owns an independent copy of your notes.

Numeric directional editing generally wraps within the field's range. On a byte field, increasing `FF` by one reaches `00`. Cursor movement and file selection do not acquire that behaviour merely because numeric values wrap.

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

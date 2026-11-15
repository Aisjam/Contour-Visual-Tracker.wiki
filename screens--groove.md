# Groove

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Compare straight timing and swing. Enter from Chain with Select+Up and choose a groove using L1/R1. A 6/6 pair is even. On one cell, use A+Up to make 7/5. The pair still totals twelve ticks, but the second step is later. Play a repeating pattern to hear it; Select+Down returns to Chain.

## Screen controls and behaviour

Groove changes the duration of paired steps. A 6/6 pair is even; changing it to 7/5 delays the second step while keeping twelve ticks across the pair.

Navigation: Select + Up from Chain enters Groove. From Groove, Select + Down returns to Chain, Left opens Project and Up opens Scale. The source-reviewed safe return is Select + Down; the Groove handler does not implement the older documented B-to-return action.

| Gesture | Result |
| --- | --- |
| Left/Right | Select one of sixteen cells. |
| L1/R1 | Select the previous/next groove, wrapping across 00–1F. This also changes the selected project groove. |
| A + Up/Down | Increase/decrease the selected tick count; its paired cell changes oppositely. Values wrap within 1–11. |
| Start | Shared transport action. |

Changes are copied into the project timing and marked dirty by the application. Older statements that this is only a silent session fixture are obsolete. The scene itself has no dedicated editing dialog, clipboard or TEMP handler.

## What should be here

| Documentation still to add |
| --- |
| An annotated Groove screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_TRACKER.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

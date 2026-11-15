# Mixer

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Find the cause of a loud mix. Start a known pattern, open Mixer from Song with Select+Down, and compare track, return and master meters. Select MASTER and adjust the appropriate output/limiter control. Individual meter columns are not faders. If one instrument is excessive, return to its output GAIN or sends.

## Screen controls and behaviour

Mixer shows what is actually sounding and provides master processing. It is useful when a sound is too loud, a return is unexpectedly active, or the final mix needs adjustment. Track and bus meters are not individual gain faders.

Enter with Select+Down from Song. Up returns to Song, Left goes to VIS, Right to Performance and Down to Effects.

| Control | Result |
| --- | --- |
| D-pad | Move focus; Up/Down selects master rows when MASTER is focused |
| L1/R1 | Move between meter/master columns |
| A on COLOUR, SATURATION or OOT | Open that master module's preset list |
| A on LIMITER | Toggle limiter |
| A + direction on numeric master row | Adjust by one parameter step; Right/Up increases, Left/Down decreases |
| B or Y when a module is open | Return from custom controls to presets, then close the module |
| B at top level | Return master row selection to its first row |

In a module list, Up/Down selects and A applies a preset, selects CUSTOM or toggles BYPASS. CUSTOM exposes the module's parameters; Up/Down chooses a row and A+direction edits. A on its bypass row toggles. The parameter's own step determines the change; the common sixteen-unit coarse edit does not apply here.

The master section includes input trim, pre-gain, output, limiter ceiling and release. Audible processing changes and meters have different jobs: a meter reading alone does not mean a track parameter is editable.

## What should be here

| Documentation still to add |
| --- |
| An annotated Mixer screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_PROJECT_MIX.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

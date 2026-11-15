# POWER RAMP

[Home](Home) · [Section index](visuals--modulation--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**Function `2D` hex · 45 decimal · Math.** Curved repeating ramp. X sets signed rate; Y sets exponent. Middle exponent is linear.

## Configure the function

1. In VIS, open Y MATRIX and select PC1 for slot C or PD1 for slot D.
2. Open the function picker from the selector and choose **POWER RAMP**.
3. Edit X at PC2/PD2 and Y at PC3/PD3 by holding A with directions, then release A to apply; B cancels the numeric edit.
4. Choose a destination at PC4/PD4 and check source/lane, route enable, depth, neutral offset and clamps in the source/routing panel.

## Inputs and units

| Input | Panel cell | Curve | Physical range |
| --- | --- | --- | --- |
| Rate | PC2 / PD2 | BN | -10 to 10 |
| Exponent | PC3 / PD3 | UN | 0.1 to 10 |

Every modern input retains all 256 raw codes `00–FF`. UL is unipolar linear, BL bipolar linear, UN unipolar nonlinear, BN bipolar nonlinear and STEP a discrete selector. Nonlinear mappings are piecewise rather than a single exponential knob curve. Bipolar 7F/80 is exactly neutral. This function has an explicit middle anchor of 1 for its aspect/exponent control. See [curve tables](visuals--curves) before deriving a physical value from a byte.

## Routing and a first use

Choose a continuous visible destination, such as a supported scale or algorithm parameter. Start with low depth, set X and Y within the listed ranges, then increase depth until the change is visible. Audio followers need a nonzero selected source; tracker functions need events on the selected lane. A Math/noise generator can be explored without a note stream using the appropriate internal/stopped preview.

Envelope/slew times are seconds; beat gates and divisions use musical beats. Modern Vector/Math rates follow musical time while playing. The field description above governs this function’s specific clock. A source output alone does not change the picture until routing is enabled and targets a meaningful destination.

## Saving and legacy presets

Function, source and routing settings are authored VIS state. Runtime motion does not overwrite their base values. An OLD mapping retains its old range/gain until explicitly converted with X on an OLD X/Y cell or by choosing a different function. That conversion can change the image; ordinary Save does not silently perform it.

## What should be here

| Documentation still to add |
| --- |
| A short animation with input/output values visible, an exact useful route preset and a verified clock/reset example. |

## Evidence and verification

Repository sources used for this page:

- `src/core/visualiser/Modulation/VISModulation.hpp`
- `src/core/input/VISPicker.hpp`
- `src/core/visualiser/Modulation/VISParameters.hpp`
- `docs/vis-value-curves.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# Parameter curves and transitions

[Home](Home) · [Section index](visuals--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

New modulation slots use parameter-specific ranges instead of the 1x/2x/4x/8x
output-gain gesture. PC2/PC3 and PD2/PD3 retain every 00-FF input code. The matrix
shows UL (unipolar linear), BL (bipolar linear), UN (unipolar nonlinear), BN
(bipolar nonlinear), or STEP (integer/option selector), plus the mapped value.
The modulator picker shows ranges. X on a vector destination still selects its
AUTO/X/Y/Z component.

## Curve contract

`ValueCurve` uses one bounded piecewise-linear interpolator, without SDL or
allocation. Input coordinates, output fractions, minimum and maximum are
configurable. Fractional input is retained for preset interpolation; numeric
output is not rounded. STEP alone quantises its destination value.

| Input | UN default | BN default |
|---|---:|---:|
| 00 | 0 | -10 |
| 3F / 40 | 1 | -3 |
| 7F / 80 | 3 | 0 |
| BF / C0 | 6 | 3 |
| FF | 10 | 10 |

Interpolation is continuous, with intentional one-code flat intervals between
regions. All 256 codes remain editable; the paired boundaries share outputs.
BL has two linear halves and the same exact 7F/80 zero pair. Bipolar negative
and positive extents can differ. Ellipse aspect and Power Ramp/Fade exponents
have an explicit middle anchor of 1. All mappings are versioned metadata;
changing them later requires a compatibility decision.

## Parameters

Ranges below are generator inputs before routing depth. Spatial sizes use the
existing normalized VIS coordinates. Vector and Math rates use musical beats
while playing or elapsed seconds for Internal/stopped preview. Scalar envelope
and slew times are seconds; tracker gates/divisions use beats. Legacy slots keep
their original clock/range semantics.

| ID (hex) | Algorithm | Mod X | Curve X | Range X | Mod Y | Curve Y | Range Y |
|---|---|---|---|---|---|---|---|
| 01 | BEAT PULSE | Decay | UN | 0.015 to 2 | Strength | UN | 0 to 10 |
| 02 | BEAT DIVIDER | Division | STEP | 1 to 16 | Depth | UN | 0 to 10 |
| 03 | BEAT GATE | Duty | UL | 0 to 1 | Softness | UN | 0 to 1 |
| 04 | EUCLIDEAN | Steps | STEP | 1 to 32 | Fill | UL | 0 to 1 |
| 05 | SWING | Amount | UL | 0 to 1 | Offset | BL | -180 to 180 |
| 06 | BASS FOLLOW | Sensitivity | UN | 0 to 10 | Smoothing | UN | 0.005 to 2 |
| 07 | MID FOLLOW | Sensitivity | UN | 0 to 10 | Smoothing | UN | 0.005 to 2 |
| 08 | TREBLE FOLLOW | Sensitivity | UN | 0 to 10 | Smoothing | UN | 0.005 to 2 |
| 09 | TRANSIENT | Threshold | UN | 0 to 1 | Decay | UN | 0.02 to 3 |
| 0A | SPECTRAL FLUX | Sensitivity | UN | 0 to 10 | Hold | UN | 0.02 to 3 |
| 0B | NOTE BURST | Strength | UN | 0 to 10 | Lifetime | UN | 0.03 to 3 |
| 0C | VELOCITY | Response | UN | 0.2 to 4 | Smoothing | UN | 0.005 to 2 |
| 0D | PITCH FOLLOW | Range | UL | 12 to 127 | Glide | UN | 0.005 to 2 |
| 0E | TRACK ACTIVITY | Density | UN | 0 to 10 | Hold | UN | 0.02 to 3 |
| 0F | PHRASE MORPH | Transition | UN | 0.01 to 4 | Amount | UN | 0 to 10 |
| 10 | CHAIN SHIFT | Transition | UN | 0.01 to 4 | Strength | UN | 0 to 10 |
| 11 | RANDOM WALK | Step Size | UN | 0 to 1 | Slew | UN | 0.01 to 2 |
| 12 | SAMPLE HOLD | Rate | UN | 0 to 10 | Randomness | UL | 0 to 1 |
| 13 | PERLIN DRIFT | Amplitude | UN | 0 to 10 | Speed | UN | 0 to 10 |
| 14 | PENDULUM | Frequency | UN | 0 to 10 | Damping | UN | 0 to 10 |
| 15 | CIRCLE | Speed | BN | -10 to 10 | Radius | UN | 0 to 10 |
| 16 | ELLIPSE | Speed | BN | -10 to 10 | Aspect Ratio | UN | 0.125 to 8 |
| 17 | SPIRAL | Turns | STEP | 1 to 16 | Expansion | BN | -10 to 10 |
| 18 | FIGURE 8 | Speed | BN | -10 to 10 | Width | UN | 0 to 10 |
| 19 | LISSAJOUS | X Ratio | STEP | 1 to 16 | Y Ratio | STEP | 1 to 16 |
| 1A | VECTOR NOISE | Frequency | UN | 0 to 10 | Spread | UL | 0 to 128 |
| 1B | ORBIT DRIFT | Speed | BN | -10 to 10 | Wander | UN | 0 to 10 |
| 1C | SCROLL | Speed X | BN | -10 to 10 | Speed Y | BN | -10 to 10 |
| 1D | ROSE | Petals | STEP | 1 to 12 | Radius | UN | 0 to 10 |
| 1E | SWIRL | Speed | BN | -10 to 10 | Strength | UN | 0 to 10 |
| 1F | ORBIT 3D | Speed | BN | -10 to 10 | Inclination | BL | -90 to 90 |
| 20 | HELIX | Turns | BN | -10 to 10 | Pitch | BN | -10 to 10 |
| 21 | SPHERE | Speed | BN | -10 to 10 | Latitude | BL | -90 to 90 |
| 22 | TORUS | Major Radius | UN | 0 to 10 | Minor Radius | UN | 0 to 10 |
| 23 | VECTOR3 NOISE | Frequency | UN | 0 to 10 | Spread | UL | 0 to 128 |
| 24 | FLOW FIELD | Scale | UN | 0.125 to 8 | Strength | UN | 0 to 10 |
| 25 | CAMERA DRIFT | Speed | UN | 0 to 1 | Range | UN | 0 to 10 |
| 26 | ROTATION 3D | Speed | BN | -10 to 10 | Axis | STEP | 0 to 6 |
| 27 | LINEAR | Slope | BN | -10 to 10 | Offset | BL | -10 to 10 |
| 28 | QUADRATIC | Initial Speed | BN | -10 to 10 | Acceleration | BN | -10 to 10 |
| 29 | SINE | Rate | BN | -10 to 10 | Phase | UL | 0 to 360 |
| 2A | TRIANGLE | Rate | BN | -10 to 10 | Peak Position | UL | 0 to 1 |
| 2B | SAW | Rate | BN | -10 to 10 | Phase | UL | 0 to 360 |
| 2C | PULSE | Rate | UN | 0 to 10 | Width | UL | 0 to 1 |
| 2D | POWER RAMP | Rate | BN | -10 to 10 | Exponent | UN | 0.1 to 10 |
| 2E | EASE | Rate | BN | -10 to 10 | Smoothness | UL | 0 to 1 |
| 2F | STAIRCASE | Rate | BN | -10 to 10 | Steps | STEP | 2 to 32 |
| 30 | BOUNCE | Rate | UN | 0 to 10 | Decay | UN | 0 to 10 |
| 31 | SLIDE | Direction | STEP | 0 to 3 | Progress | UL | 0 to 1 |
| 32 | WIPE | Direction | STEP | 0 to 3 | Progress | UL | 0 to 1 |
| 33 | FADE | Exponent | UN | 0.1 to 10 | Progress | UL | 0 to 1 |
| 34 | IRIS | Shape | STEP | 0 to 2 | Progress | UL | 0 to 1 |
| 35 | BARN DOOR | Axis | STEP | 0 to 1 | Progress | UL | 0 to 1 |
| 36 | SPLIT | Axis | STEP | 0 to 1 | Progress | UL | 0 to 1 |
| 37 | CLOCK WIPE | Starting Angle | UL | 0 to 360 | Progress | UL | 0 to 1 |
| 38 | BLINDS | Orientation | STEP | 0 to 1 | Progress | UL | 0 to 1 |
| 39 | CHECKER | Cell Size | STEP | 1 to 32 | Progress | UL | 0 to 1 |
| 3A | DITHER | Pattern | STEP | 0 to 2 | Progress | UL | 0 to 1 |
| 3B | DISSOLVE | Seed | STEP | 0 to 255 | Progress | UL | 0 to 1 |
| 3C | SHRINK | Anchor | STEP | 0 to 8 | Progress | UL | 0 to 1 |
| 3D | SPIN OUT | Turns | BN | -10 to 10 | Progress | UL | 0 to 1 |
| 3E | SLICE OUT | Strip Count | STEP | 2 to 32 | Progress | UL | 0 to 1 |

## Transitions

Transitions (decimal IDs 49-62) use the same C/D function selector. Their destination
cell reads LAYER OUTPUT: they act on the finished visual layer, not on a scalar
routing target. Route enable remains a bypass. X is the modifier and Y is always
linear progress: 00 fully visible, FF fully hidden. Depth/gain do not attenuate
transition progress. At FF there is no rendered output, including cached artwork
and feedback. Other layers and the application HUD remain unaffected.

Animate Y 00 to FF, switch the visual or transition, then animate FF to 00.
Switching between transition types preserves Y. Switching from a regular
modulator to a transition initializes Y to 00. Progress never runs itself.

Manual edits, Phrase automation and Tables can drive Y. Destination 46 hex
(decimal 70) adds to C Progress; 47 hex (71) adds to D Progress. To drive D with
C, select a Math generator in C, target D Progress, select a transition in D,
and leave D's Y at 00. Existing routing depth sets modulation strength; use depth
1 for full-range control. Progress contributions are evaluated after both slots,
so either slot can drive the other independent of order.

Directions are left/right/up/down. Iris shapes are circle/square/diamond.
Axis/orientation choices are horizontal/vertical. Shrink anchors are centre,
then clockwise from top-left. Dither patterns are Bayer/diagonal/columns.

The SDL output adapter applies C then D using reusable render targets and a
bounded 80x60 cell mesh. Masks have crisp 8px steps at 640x480. Texture transforms
use nearest sampling; there is no per-frame texture allocation or readback.
One or two extra passes are used only while transitions are active. RG35XX H
performance has not been measured.

## Compatibility

Old VIS bodies retain old ranges, clamps and saved gains. Their matrix cells show
OLD. X on an OLD X/Y cell explicitly opts that slot into the new curves and clears
its gain; this reinterprets its existing bytes and can change the image. Selecting
a different modulator also opts that slot into new curves. Merely loading, editing
an old numeric value, or saving an old preset does not convert it. There is no
automatic lossy conversion. Preset morphs do not blend X/Y across different mapping
versions. See CTP/CTL v61 (repository reference: `file-formats/project-v61.md`).

Normal modern scalar/vector routing permits signals up to +/-10 before destination
limits. Nondefault saved clamp ranges still apply. Continuous Linear, Quadratic,
Scroll, Helix and Rotation outputs wrap only at position/rotation destinations;
normalized controls and scale retain their own limits.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/vis-value-curves.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# Canvas artwork sources and shared controls

[Home](Home) · [Section index](visuals--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

VIS IDs 43–56 append fourteen image-based effects. IDs 1–42 retain their rendering
implementations and parameter layouts. These are independently selectable VIS
algorithms, supported by the existing per-track compositor and CTV preset bank.

## Using artwork

1. Save artwork from Art Canvas into the content root's `Artwork` directory.
2. In a VIS instrument, open Y MATRIX and choose a Canvas algorithm in ALGORITHM.
3. With ALGORITHM selected, press X, then choose ART CANVAS.
4. Choose BANK (an artwork subfolder), IMAGE (CTG or legacy CTA), and SOURCE.
5. SOURCE offers Full Composite, the separate Background, and the artwork's actual
   layer names. A selected layer is available independently of its saved visibility.
6. Hold A on a control, adjust with the D-pad and release A to apply. B cancels.
   The live visual previews numeric edits. Core controls remain in the main matrix.

The browser is a lightweight index of existing artwork files, not a new bank
format. It lists up to 512 files, scans at most 4096 entries and eight nested
folder levels. Refresh Artwork reloads sources after external artwork or CTB edits.
Opening the Canvas panel also refreshes the index. Unsaved Art Canvas edits must
be saved before VIS can use them.

References are relative to `StoragePaths::artwork()` and retain the artwork's
linked CTB reference. Share the CTG and its CTB with their relative paths intact.
No masks are embedded or copied by selecting a source. Missing/invalid sources
render transparently, retain their saved reference and show a message in VIS.
Changing IMAGE or SOURCE preserves the animation clock and clears old feedback.

## Seven shared controls

All fourteen modes expose these meaningful controls in the Canvas panel:

| Control | Values and default | Creative effect / implementation |
| --- | --- | --- |
| Addressing | Repeat, Mirror, Clamp, Transparent; Repeat | Tiles, reflected borders, edge extension or isolated artwork; common sampler. |
| Clock | Free, 4 Beats, 2 Beats, 1 Beat, Half Beat, Beat Reset, Phrase Reset; Free | Integrated time uses MusicSignals beat deltas and lane phrase counters. Free time is used while stopped. Divisions scale the phase before effect speed. |
| Sampling | Nearest, Linear; Nearest | Crisp or smoothly interpolated transformed pixels; interpolation preserves premultiplied alpha. |
| Centre X | −1 to +1; 0 | Horizontal origin/UV position; shifts mappings and camera position for terrain. |
| Centre Y | −1 to +1; 0 | Vertical origin/UV position; positions lenses, folds and radial mappings. |
| Audio Depth | 0–100%; 0 | Existing source A chooses Master/Bass/Mid/Treble/Tracker/Internal telemetry. Smoothed energy drives coordinate displacement, magnification or terrain height. Automatic uses master energy. |
| Feedback | 0–100% strength; 0 | Mixes up to 95% of the previous premultiplied frame for trails. Reset on source, mode or resolution change. |

VFX destination category CANVAS appends wire IDs 63–69 in the same order.
These destinations add signed modulation to normalized authored values. Existing
route depth, neutral, inversion and bounds apply. Existing parameter/spatial IDs
0–62 are unchanged. Algorithm-selection VFX now spans the expanded 56-mode library. The Canvas category is only shown for Canvas algorithms.
Shared settings persist and continuous controls morph between presets of the
same Canvas algorithm. Source references, addressing, clocks and sampling are
discrete and follow the dominant preset. Main-matrix Table and macro automation
continues to use its original sixteen addresses; the extra Canvas panel does
not silently reuse those addresses.

## Algorithms and main-matrix controls

IDs below are decimal; the VIS display shows hexadecimal 2B–38.

The seven entries in each row are PA2, PA3, PA4, PB1, PB2, PB3 and PB4.
Signed speed controls use the middle value for stop and the ends for opposing
directions. Speed phases are integrated independently, so speed changes retain the current animation position. The existing final-three-value recall behaviour is unchanged.

| ID | Algorithm | Controls |
| --- | --- | --- |
| 43 | Canvas Rotozoom | Rotation Speed, Zoom, Zoom Speed, Drift X, Drift Y, Contrast, Brightness |
| 44 | Texture Tunnel | Depth, Travel Speed, Twist, Radius, Rotation Speed, Stretch, Brightness |
| 45 | Perspective Floor | Horizon, Camera Height, Forward Speed, Rotation, Strafe, Distance, Brightness |
| 46 | Sine Ribbon | Ribbon Width, Amplitude, Frequency, Twist, Wave Speed, Image Scroll, Brightness |
| 47 | Textured Shapes | Shape (Cube/Sphere/Cylinder), Rotation X, Rotation Y, Rotation Z, Scale, Perspective, Lighting |
| 48 | Copper Raster | Band Count, Phase, Palette Shift, Brightness, Speed, Image Mix, Contrast |
| 49 | Plasma Mapping | Wave A, Wave B, Colour Cycle, Distortion, Speed, Image Mix, Brightness |
| 50 | Canvas Lens | Radius, Strength, Lens Count, Movement, Speed, Distortion Type, Brightness |
| 51 | Waving Flag | Wave X, Wave Y, Fold Depth, Lighting, Wave Speed, Image Scroll, Scale |
| 52 | Voxel Landscape | Height, Camera Speed, Horizon, Detail, Rotation, Distance, Brightness |
| 53 | Radial Scroller | Radius, Radial Speed, Wave Amount, Rotation, Frequency, Wave Speed, Brightness |
| 54 | Texture Kaleidoscope | Symmetry, Rotation, Zoom, Centre, Zoom Speed, Distortion, Brightness |
| 55 | Canvas Sine Scroller | Scroll Speed, Direction, Amplitude, Frequency, Phase, Wave Speed, Secondary Wave |
| 56 | Canvas Twister | Width, Rotation Speed, Twist Amount, Wave Amount, Wave Speed, Image Scroll, Lighting |

Rotozoom crossfades staggered zoom octaves so each scale reset is invisible;
this is continuous apparent zoom into a repeating image, not extra image detail.
Kaleidoscope crossfades adjacent closed integer symmetries, avoiding a polar seam
while automating symmetry. Radial wave frequency uses integer angular harmonics.
Terrain is a bounded height-field column renderer using artwork luminance, with
camera clearance above the maximum height and transparent source holes retained.
Shapes use analytic cube, sphere and cylinder intersections rather than a new
3D library. The cylinder includes textured end caps.

Canvas Sine Scroller additionally exposes Wave 2 Frequency, signed Wave 2 Speed,
Wave 2 Phase and Line / Column in its Canvas panel. Scroll direction spans a full
turn, supporting horizontal, vertical and diagonal movement. Both oscillators
have independent frequency, phase and direction; scroll speed is separate.
Wave speed's centre stops that oscillator. Audio Depth and Clock apply normally.

Canvas Twister (ID 56, displayed as 38) repeats the selected artwork on all four
faces of a square column. Each output scanline rotates one square slice; only
front-facing spans sample the source. Geometry is calculated once per row and
uses the existing premultiplied sampler, feedback and reusable output buffer.
Transparent artwork remains transparent; there are no end caps or rear faces.

Its matrix controls are Width, Rotation Speed, Twist Amount, Wave Amount,
Wave Speed, Image Scroll and Lighting. Width sets the column radius; Twist Amount
adds up to two turns from top to bottom, and Wave Amount adds a travelling bend
in the twist angle. Audio Depth increases twist/wave amplitude. Centre X moves
the column and Centre Y shifts the texture and twist origin. Rotation Speed,
Wave Speed and Image Scroll have independent integrated phases and stop at their
middle value. Lighting shades turning faces without changing source alpha.

## Algorithm picker preview

The ALGORITHM browser reserves its lower-right corner for a 160 x 120 live
preview below the description. The full fifteen-row list stays on the left. D-pad browsing,
A to apply and B to cancel retain their existing behavior.

After the highlight settles for 120 ms, a separate preview engine animates at
up to 20 updates per second using low quality and the current music signals.
Its state, clocks, feedback and rendering buffers are separate from active VIS.
Algorithm-selection routes and tracker/Table parameter automation cannot replace
the highlighted choice; other authored settings are retained. Browsing does not
publish project edits. The active visual continues normally behind the picker.

Canvas modes use the selected saved artwork/layer through the shared cache. If
no valid source is available, a cached glyph pattern appears with a DEMO ART
label. This fallback belongs only to the picker; normal VIS still reports missing
artwork. Preview resources are released on closing the picker or leaving VIS.
No saved format changes are required. Handheld frame-time profiling is pending.

## Unsupported source behaviours

Unsaved live Art Canvas mirroring, animated CTG playback and source-to-source crossfades are not implemented. Share linked CTG and CTB files with their relative paths intact.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/vis-art-canvas.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

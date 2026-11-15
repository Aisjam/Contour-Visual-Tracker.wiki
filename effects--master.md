# Master processing and limiter

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

The Mixer retains its active-lane stereo track meters (up to twelve) and four FX meters at their
existing positions. The lower editor area adds MASTER and a separate far-right
output/limiter meter. Preset panels occupy only this lower area; they never cover
the track/return meters or limiter meter. FX meters now measure each processor's
wet output, including output forwarded to another FX slot. This telemetry does
not add the return to the mix a second time.

Open Mixer with Select+Down from Song. Left/Right or L1/R1 selects tracks, FX1–4,
and MASTER. In MASTER, Up/Down selects Colour, Saturation, OOT, input trim,
pre-limiter gain, output gain, limiter enable, ceiling and release. A opens a
creative module's existing-style side list; Up/Down selects a preset and A applies
it live. CUSTOM opens parameter rows, including independent bypass. A+direction
edits values. B/Y returns through the panel and then to the processing list.
Transport and Select navigation retain their global handling.

Colour uses low/high shelves, three peaking bands, optional high/low-pass filters,
low-shelf bass enhancement, and mid/side stereo width. Preset names describe
Contour interpretations, not hardware emulations. Saturation offers soft clip,
hard clip, clean, tape, valve, transistor, overdrive, wavefold, alias, bit crush and sample-rate reduction
modes, with tone filtering, bias, wet/dry, output trim and DC removal. Digital
CUSTOM modes show their bit/rate controls. OOT is stereo-linked, peak-detected,
soft-knee compression with attack/release, makeup and parallel mix. DYNAMITE is
explicitly unavailable; there is no multiband or upward compressor in this version.

The existing PlaybackEngine routes the float dry sum plus EffectChain's already
routed returns through MasterBus once per mixed stereo frame. AudioEngine retains
its existing block loop, and finishes meter snapshots at the block boundary.
No per-voice master processing or second audio engine is introduced. Stage order:
input trim → Colour → Saturation → OOT → pre-limiter gain → limiter → output trim
→ finite-value sanitization and sample clamp. Existing pre-master HUD telemetry
retains its meaning. The new meter measures final output, reduction, peak hold,
and pre-limiter overload. Peak hold lasts 500 ms then decays.

The limiter has a fixed 2 ms stereo-linked delay, including while bypassed.
A bounded monotonic peak queue drives an attack ramp and release envelope, with
a linked delayed-sample ceiling guard. AUTO varies release with reduction depth (approximately 80–240 ms). This is a sample-peak limiter, not a true-peak limiter. Output
gain cannot exceed unity. A fixed position-history ring compensates the published
playhead for master lookahead; offline selection rendering discards priming frames
and drains the delayed end without extending the exported selection. Device
queue latency is unchanged. Stop/bind clears DSP and delay state; pause freezes it.

DSP storage is bounded and allocated before playback. Configuration uses the
existing prepared-project adoption path. Numeric parameters and filter coefficients
smooth over 10 ms; saturation algorithms crossfade. No callback allocation, file
access, new locks, or SDL rendering is introduced. Track meters keep their existing
publication; master/return telemetry uses a separate versioned 32-bit atomic
snapshot with three bounded reader retries. Graphic menu contents are cached
until the settings or active section change.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/master-bus.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

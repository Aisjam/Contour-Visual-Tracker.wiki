# Dry, sends, returns and performance routing

[Home](Home) · [Section index](effects--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

An instrument’s DRY gain and SB1–SB4 sends feed independent paths. The four effects buses receive direct sends and any preceding bus routed NEXT/BOTH. MASTER returns only wet output to the stereo master; NEXT forwards only; BOTH does both. Forward-only edges prevent a routing feedback cycle, although an effect can have internal feedback.

## Example: filtered delay

1. Assign FILTER to SB1 and DELAY to SB2.
2. Route SB1 to NEXT and SB2 to MASTER.
3. Raise a sound’s SB1 send; leave SB2 at zero if you want all its delayed input filtered first.
4. Decide separately how much instrument DRY to retain.
5. Change FILTER cutoff and compare the delayed return.

Using BOTH on SB1 would also add its filtered return directly to master, increasing level. Setting a bus OFF does not pass another dry copy down the chain.

## Runtime controls

Track volume/mute precedes dry/send accumulation. Muting stops a lane’s new contribution but shared delay/reverb tails remain. Normal Mixer return meters measure processor wet output, including forwarded output; they do not add that signal to the mix again.

Performance’s held-A route temporarily replaces armed lanes’ normal sends with one selected enabled bus. Releasing A or leaving the gesture restores normal sends. Tracker SB commands and release behaviour have their own lifecycle; consult the FX reference. The source’s authored send values remain separate from runtime overrides.

## Evidence and verification

Repository sources used for this page:

- `docs/effects.md`
- `docs/master-bus.md`
- `docs/performance.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

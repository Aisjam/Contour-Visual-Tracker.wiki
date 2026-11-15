# Tracker command reference

[Home](Home) · [Section index](reference--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

This index is generated from the current picker’s **64 entries** (48 ordered commands plus sixteen matrix addresses), not the older “71 commands” prose count. Legacy hidden commands remain decodable but are not normal picker entries.

## Note

- [ARP — Arpeggio / Octaves And Colour](reference--fx--arp)
- [SLD — Slide To Note / Ticks](reference--fx--sld)
- [PBN — Pitch Bend / Semitones Per Step](reference--fx--pbn)
- [VIB — Vibrato / Speed Depth](reference--fx--vib)
- [CRD — Chord / Library Id](reference--fx--crd)
- [INV — Chord Inversion / Signed Rotations](reference--fx--inv)
- [SPR — Chord Spread / Voicing 00-0A](reference--fx--spr)
- [ARC — Arpeggio / Tick Speed And Mode](reference--fx--arc)

## Trigger

- [RET — Retrigger / Ticks](reference--fx--ret)
- [DLY — Note Delay / Ticks](reference--fx--dly)
- [MTM — Microtiming / 1/256 Step](reference--fx--mtm)
- [GAT — Gate / Ticks](reference--fx--gat)
- [OFF — Release / Tick Offset](reference--fx--off)
- [KIL — Hard Stop / Tick Offset](reference--fx--kil)

## Level

- [VOL — Volume / Ff Unity](reference--fx--vol)
- [PAN — Pan / 80 Centre](reference--fx--pan)
- [SB1 — Bus 1 / Track Send](reference--fx--sb1)
- [SB2 — Bus 2 / Track Send](reference--fx--sb2)
- [SB3 — Bus 3 / Track Send](reference--fx--sb3)
- [SB4 — Bus 4 / Track Send](reference--fx--sb4)
- [SBR — Release This Column Send](reference--fx--sbr)

## Sample

- [POS — Sample Start / Fraction](reference--fx--pos)
- [REV — Sample Direction](reference--fx--rev)
- [SLC — Sample Slice](reference--fx--slc)

## Filter

- [CUT — Filter Cutoff](reference--fx--cut)
- [RES — Filter Resonance](reference--fx--res)

## Sequence

- [TMP — Tempo / Bpm (00 = 256)](reference--fx--tmp)
- [GRV — Groove Slot](reference--fx--grv)
- [TBL — Automation Table](reference--fx--tbl)
- [TBX — Auxiliary Table / Ff Stops](reference--fx--tbx)
- [REP — Repeat Parameter / Signed Delta](reference--fx--rep)
- [RTO — Repeat Target Value](reference--fx--rto)
- [SCL — Scale / Key And Mode](reference--fx--scl)
- [SCA — Track Scale Slot / 00-0F](reference--fx--sca)
- [SCG — Global Scale Slot / 00-0F](reference--fx--scg)
- [TIC — Table Ticks](reference--fx--tic)

## Probability

- [CHN — Chance / Ff Always](reference--fx--chn)
- [NTH — Every Nth Phrase Pass](reference--fx--nth)
- [RND — Random Fx Value / Signed Range](reference--fx--rnd)
- [RNU — Random Fx Value / Upward Range](reference--fx--rnu)
- [SED — Track Random Seed](reference--fx--sed)

## Navigation

- [THO — Table Row / 0X Main 1X Aux](reference--fx--tho)
- [HOP — Jump / Local Chain Step](reference--fx--hop)
- [SNG — Song Jump / Position 00-Fe](reference--fx--sng)

## Instrument

- [INS — Instrument / 00-7F Or 80-8F](reference--fx--ins)

## Synthesizer

- [PRE — Synth Preset](reference--fx--pre)
- [PHN — Phoneme / 00-26 Speech, 27-2C Control](reference--fx--phn)
- [BNK — Parameter Matrix Bank / 00-Ff](reference--fx--bnk)

## ModMatrix

- [P1A — Param 1 / A](reference--fx--p1a)
- [P1B — Param 1 / B](reference--fx--p1b)
- [P1C — Param 1 / C](reference--fx--p1c)
- [P1D — Param 1 / D](reference--fx--p1d)
- [P2A — Param 2 / A](reference--fx--p2a)
- [P2B — Param 2 / B](reference--fx--p2b)
- [P2C — Param 2 / C](reference--fx--p2c)
- [P2D — Param 2 / D](reference--fx--p2d)
- [P3A — Param 3 / A](reference--fx--p3a)
- [P3B — Param 3 / B](reference--fx--p3b)
- [P3C — Param 3 / C](reference--fx--p3c)
- [P3D — Param 3 / D](reference--fx--p3d)
- [P4A — Param 4 / A](reference--fx--p4a)
- [P4B — Param 4 / B](reference--fx--p4b)
- [P4C — Param 4 / C](reference--fx--p4c)
- [P4D — Param 4 / D](reference--fx--p4d)

## Evidence and verification

Repository sources used for this page:

- `src/core/input/FxPicker.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

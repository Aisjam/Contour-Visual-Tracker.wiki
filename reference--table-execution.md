# Table execution matrix

[Home](Home) · [Section index](reference--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

The current picker permits authored commands that the Table interpreters do not execute. This matrix comes from `tableFxSupported`, `visualTableFxSupported` and the TablePlayback dispatch. Saving a command is not evidence of an audible effect.

| Command | Audio Table | Visual Table |
| --- | --- | --- |
| [ARP](reference--fx--arp) | Yes | No |
| [SLD](reference--fx--sld) | No | No |
| [PBN](reference--fx--pbn) | Yes | No |
| [VIB](reference--fx--vib) | Yes | No |
| [CRD](reference--fx--crd) | No | No |
| [INV](reference--fx--inv) | No | No |
| [SPR](reference--fx--spr) | No | No |
| [ARC](reference--fx--arc) | Yes | No |
| [RET](reference--fx--ret) | No | No |
| [DLY](reference--fx--dly) | No | No |
| [MTM](reference--fx--mtm) | No | No |
| [GAT](reference--fx--gat) | No | No |
| [OFF](reference--fx--off) | Yes | Yes |
| [KIL](reference--fx--kil) | Yes | Yes |
| [VOL](reference--fx--vol) | Yes | No |
| [PAN](reference--fx--pan) | Yes | No |
| [SB1](reference--fx--sb1) | No | No |
| [SB2](reference--fx--sb2) | No | No |
| [SB3](reference--fx--sb3) | No | No |
| [SB4](reference--fx--sb4) | No | No |
| [SBR](reference--fx--sbr) | No | No |
| [POS](reference--fx--pos) | No | No |
| [REV](reference--fx--rev) | No | No |
| [SLC](reference--fx--slc) | No | No |
| [CUT](reference--fx--cut) | No | No |
| [RES](reference--fx--res) | No | No |
| [TMP](reference--fx--tmp) | No | No |
| [GRV](reference--fx--grv) | No | No |
| [CHN](reference--fx--chn) | No | No |
| [NTH](reference--fx--nth) | No | No |
| [RND](reference--fx--rnd) | No | No |
| [RNU](reference--fx--rnu) | No | No |
| [SED](reference--fx--sed) | No | No |
| [TBL](reference--fx--tbl) | Yes | Yes |
| [TBX](reference--fx--tbx) | No | No |
| [THO](reference--fx--tho) | Yes | Yes |
| [HOP](reference--fx--hop) | Yes | Yes |
| [SNG](reference--fx--sng) | No | No |
| [REP](reference--fx--rep) | No | No |
| [RTO](reference--fx--rto) | No | No |
| [SCL](reference--fx--scl) | No | No |
| [SCA](reference--fx--sca) | No | No |
| [SCG](reference--fx--scg) | No | No |
| [INS](reference--fx--ins) | No | No |
| [PRE](reference--fx--pre) | No | No |
| [PHN](reference--fx--phn) | No | No |
| [BNK](reference--fx--bnk) | No | No |
| [TIC](reference--fx--tic) | Yes | Yes |
| [P1A](reference--fx--p1a) | No | Yes |
| [P1B](reference--fx--p1b) | No | Yes |
| [P1C](reference--fx--p1c) | No | Yes |
| [P1D](reference--fx--p1d) | No | Yes |
| [P2A](reference--fx--p2a) | No | Yes |
| [P2B](reference--fx--p2b) | No | Yes |
| [P2C](reference--fx--p2c) | No | Yes |
| [P2D](reference--fx--p2d) | No | Yes |
| [P3A](reference--fx--p3a) | No | Yes |
| [P3B](reference--fx--p3b) | No | Yes |
| [P3C](reference--fx--p3c) | No | Yes |
| [P3D](reference--fx--p3d) | No | Yes |
| [P4A](reference--fx--p4a) | No | Yes |
| [P4B](reference--fx--p4b) | No | Yes |
| [P4C](reference--fx--p4c) | No | Yes |
| [P4D](reference--fx--p4d) | No | Yes |

Audio Tables additionally execute hidden legacy ARL/ACL compatibility commands. TRN is relative transpose; blank returns to zero. VEL multiplies the original velocity; blank is FF/unity. Matrix cells are retained in visual Table state until replaced or reset by a new note/Table transition; OFF/KIL ends those overrides, not the visual layer itself.

HOP/THO transitions are deferred, with at most one effective jump per row boundary. A missing Table is neutral. Instrument assignment, enabled state and tick divider belong to the project; browsing another Table does not reassign the source.

## Evidence and verification

Repository sources used for this page:

- `src/core/tracker/FxRegistry.hpp`
- `src/core/tracker/TableData.hpp`
- `src/core/audio/TablePlayback.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

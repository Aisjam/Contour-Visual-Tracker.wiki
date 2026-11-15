# Arrangement markers

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Song has one optional organisational marker per arrangement position (00-FE).
Markers are project metadata and never participate in playback resolution.

Double-tap UP within 300 ms while already on the first lane to enter the marker
strip. Holds/repeats do not count as taps. LEFT/RIGHT moves through the same
positions and horizontal scroll window as the grid. DOWN returns to the first
lane. Hold B and press UP/DOWN to jump to the marker strip/last active lane,
keeping the position. Bare B's existing unmute/copy action resolves on release
so a navigation chord cannot accidentally change the document.

With an existing marker highlighted, triple-tap B for Core, L1 for Signal,
L2 for Pulse, R2 for Flash or R1 for Tone. Repeating the same colour clears it.
The marker and its whole column use that colour, including empty cells;
explicit cell bookmarks take priority. These gestures do not unmute tracks or
create Chains. Colour changes support undo and persist in
CTP/CTL v55 (repository reference: `file-formats/project-v55.md`).

A opens the shared TagSelect-skinned panel. The three categories have ten rows,
including Custom, with a separate Clear Marker footer below them. Directional
input selects; A assigns; B cancels. Reopening restores the current preset or
Custom row. Custom opens the existing NameEditor keyboard with the saved text.
Its SAVE action commits; CANCEL returns to the picker. Text uses the existing
32-character keyboard limit. Vertical labels use the existing 6x6 small font with seven-pixel advance and are clipped to each column without
truncating stored text. Marker focus is a tall cursor rectangle. Song status is
shown below the ruler; lane tag/time information remains beside the strip.
The strip begins below the persistent navigation HUD at y=104 and ends at y=164.
Song lanes use the same 22-pixel spacing from y=170 as Chain and Roll, preserving
twelve visible lanes and 30-pixel columns. Long marker labels remain clipped.

`SongEditor` owns marker focus and the request to open the modal. `Song` owns
modal lifecycle and captures the position and project generation before editing.
Project replacement closes the modal. `ProjectManager::setArrangementMarker`
validates, marks dirty and records a normal project undo transaction. Clearing is
represented by absence from the sparse map. Marker focus is transient and does
not alter the resume cursor schema.

The current editor moves time blocks by rotating their adjacent cells. Moving a
block containing every active lane moves its markers with it, including any
marker displaced at the edge. Partial-track moves, cell copy/cut/paste, reference
replacement, Chain duplication, and lane reorder leave song-level markers at
their positions. Song currently has no separate whole-column insert/delete API;
clearing musical cells does not delete annotations.

Rendering reuses TileFont and the shared compact-font bitmap, rotating its pixels
counterclockwise with integer coordinates. No new texture or font is created per frame.

Build and test from the configured Visual Studio/CMake environment:

```powershell
cmake --build build --config Debug --target Contour ContourArrangementMarkerTests
ctest --test-dir build -C Debug -R arrangement_markers --output-on-failure
```

The test writes Song, picker and keyboard BMP fixtures and a round-trip CTP to
`build/arrangement-marker-tests`. Physical handheld input remains a manual check.
See CTP/CTL v53 (repository reference: `file-formats/project-v53.md`) for the storage contract.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/song-arrangement-markers.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

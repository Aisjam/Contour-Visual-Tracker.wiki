# Synth Edit

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Shape and save a patch. Start with an allocated model, select a primary control and hold A+directions to edit. Double-A restores its default where supported. Use the model page for physical units and modulation behaviour. Save a CTS through preset tools for reuse; save CTP for the arrangement, allocation and Table assignment.

## Screen controls and behaviour

Synth Edit shapes the selected synth's sound. Start with one parameter and listen to its effect before adding modulation. The common controls remain similar across models, but parameter names, ranges and configuration options belong to the chosen model.

Enter with Select+Down from Synths or from a Phrase's managed synth assignment. Select+Up or Select+Down returns to the originating scene.

| Control | Result |
| --- | --- |
| D-pad | Select patch parameter or modulation field |
| A + Left/Right | Fine edit |
| A + Up/Down | Coarse edit, normally sixteen stored units |
| A, A on a primary parameter | Restore its model default |
| A + B in either order | Reset parameter/modulation field, or output control |
| B + Left/Right | Previous/next synth |
| B + Up/Down | Move through parameter groups |
| L1 or R1 without modifiers | Toggle patch/output focus |
| B + L1 | Toggle oldest/newest voice-steal policy |
| B + R1 | Cycle voice visual |
| Select + B, then D-pad | Begin/clear and extend parameter selection |
| Select + A | Paste compatible clipboard |
| Select + Y / Select + R2 + Y | Undo/redo |
| Macro button + A on supported field | Shared macro assignment |
| X on LSDW | Open its wave editor |

Output focus contains gain, pan, dry and four sends. D-pad selects, A+direction edits; gain uses one dB horizontal and three dB vertical changes, bounded -12 to +12. Resetting gain gives 0 dB. Bumper shortcuts can be delayed to release by macro handling.

### Editing radial and preset bank

Clockwise from Up: COPY, PASTE, REDO, MORPH, RESET, MODULATE where the model supports shared modulation, UNDO, MORE. MORE contains MUTATE, PRESET and model-dependent CONFIG / FACTORY or unavailable LINK. MORPH now opens the working preset bank; older notes calling it unavailable are outdated.

COPY offers parameter, group or full patch. PASTE needs compatible content. MUTATE offers strengths, restore previous and parameter lock. RESET offers parameter or confirmed full-patch reset. MODULATE focuses an existing route or a source destination. These menus use Up/Down, A and B.

PRESET contains naming, SAVE CTS, LOAD CTS, tag/colour and PRESET BANK. Legacy SAVE CTS writes the model's Sx.cts default-slot file. The bank's SAVE CTS/SAVE NEW CTV creates a new numbered export instead. Do not confuse those destinations.

In PRESET BANK, Up/Down chooses 00–1F and A opens actions: SELECT, LOAD, SAVE, COPY, PASTE, RENAME, CLEAR, INITIALISE FROM 00 and MORPH TICKS adjustments. B returns one level or closes. Loading first selects a file, then a destination slot. Occupied replacement/clear asks for confirmation. Slot 00 is the required fallback and cannot be cleared. MORPH TICKS 0 switches immediately; nonzero ticks request a transition for PRE.

### Model-specific tools

CONFIG / FACTORY uses ordinary side menus: Up/Down chooses, A enters/applies and B returns. PULSELINE exposes secondary settings and factory patches; POLYBRAIDS exposes Motion clock modes; SPELL exposes oscillator configuration and voice-profile loading. Percussion models expose their applicable factory/bank tools. An entry's presence depends on the selected model.

DRUM SEVEN banks use nested bank/slot/action menus and shared browsers. The directory-import browser accepts Start to collect eligible files in the current directory, subject to its 1–16 file limit. Replacement, clear, reset and deletion ask first. Use the displayed audition action for a slot.

LSDW's wave editor uses X to cycle its three pages and L1/R1 to select a frame. On the program page D-pad chooses controls and A+direction edits; A on PRESET applies it. On waveform pages D-pad selects a sample and A+direction changes its four-bit value. B on the generated-wave page clears that frame's edit override; on the other pages B closes. Y leaves the wave tool for the synth radial. B is therefore not a universal close action inside this editor.

[Individual synth manuals and model-specific control tables](synths--index)

## What should be here

| Documentation still to add |
| --- |
| An annotated Synth Edit screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_SOUNDS.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

# Menus, dialogs and performance overlays

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## Scene reference and shared controls

This reference covers all twenty runtime scenes in the current navigation map, plus the important overlays attached to them. It describes source-reviewed behaviour as of 3 November 2026. The controls have not all been exercised on hardware during this writing pass. Scene-specific tables take precedence over the general gestures below.

A scene is a place in the navigation map. A dialog sits over that scene and temporarily takes its input. Sample Edit, Creator Identity, file browsers and preset banks are dialogs or tools, even when they fill most of the screen. The separate development Glyph Editor is outside this runtime scene reference.

### Find the scene you need

| Work | Scenes |
| --- | --- |
| Arrange and edit music | Song, Chain, Roll, Phrase |
| Timing and automation | Groove, Scale, Table |
| Sounds | INST, INST EXT, POOL, Synths, Synth Edit |
| Mix and perform | Mixer, Effects, Performance |
| Project and exchange | Project, Connection |
| Artwork and visual playback | Art Canvas, VIS, Compositor |

Hold Select and press a direction to move one adjacent position in the map. There are gaps; a blocked direction does nothing. Navigation normally leaves playback running. A modal can capture these buttons before navigation.

| Scene | Adjacent destinations with Select |
| --- | --- |
| Song | Left Compositor; Right Chain; Up Project; Down Mixer |
| Chain | Left Song; Right Roll; Up Groove; Down Performance |
| Roll | Left Chain; Right Phrase |
| Phrase | Left Roll; Right INST; Down resolves a managed synth or visual assignment to its editor |
| INST | Left Phrase; Right Table; Up INST EXT; Down Synths |
| INST EXT | Up POOL; Down INST |
| POOL | Down INST EXT; Left Phrase; Right INST |
| Synths | Up INST; Down Synth Edit for an allocated synth |
| Synth Edit | Up or Down returns to the originating scene |
| Table | Left INST |
| Groove | Left Project; Up Scale; Down Chain |
| Scale | Left Art Canvas; Down Groove |
| Project | Left Connection; Right Groove; Up Art Canvas; Down Song |
| Mixer | Left VIS; Right Performance; Up Song; Down Effects |
| Effects | Up Mixer |
| Performance | Left Mixer; Up Chain |
| Art Canvas | Right Scale; Down Project |
| VIS | Right Mixer; Up Compositor |
| Compositor | Right Song; Up Connection; Down VIS |
| Connection | Right Project; Down Compositor |

Song cannot enter Chain from an empty cell. Phrase navigation towards INST is redirected to VIS for a visual instrument reference. Roll to Phrase resolves the current slot and may allocate an empty Phrase when required; opening a view is not always a read-only action. POOL to Phrase remembers its chosen instrument for subsequent note entry.

### Button notation and transport

A + Right means hold A, then press Right. A, A means two taps. For ordered combinations, follow the stated order; reversing B and Select can change copying into muting.

| Gesture outside a capturing dialog | Action |
| --- | --- |
| Start | Pause running playback; otherwise start from the current scene's editing context |
| Select + Start | Scene-specific all-track start; see each scene for exceptions |
| L2 + R2 + Start | Explicit stop/reset in music transport contexts |
| L2 + Start / R2 + Start | Set / clear a session start marker in the shared transport handler |
| Up + Start | Queue a Song-region start request where supported |
| Select + Y | Undo where that editor has applicable history |
| Select + R2 + Y | Redo where that editor has applicable history |
| Hold Select + L1 + R1, then press Start | Request graceful application exit; handle any unsaved-work confirmation |
| Select + direction | Navigate scenes unless the current modal owns the input |

Art Canvas uses Start for its menu. Connection owns Start for its exchange workflow. Sample Edit and sample/project browsers use it for audition or preview. Do not use the transport row as a universal dialog shortcut.

### Common menus and overlays

**Side menu:** Up/Down selects; A activates; B closes or returns to the parent flow. Disabled entries may show a reason. Left/Right are not universal paging shortcuts.

**Confirmation:** D-pad chooses a displayed button; a fresh A press activates it. B uses the dialog's configured cancellation action when provided. Read the action label: a confirmation may overwrite, clear or replace material. Closing a dialog does not also press A on the scene beneath it.

**Text keyboard:** Up/Down moves between the text, keys and bottom action row. Left/Right moves the insertion point on the text row or selects a key/action elsewhere. A inserts a character or activates RANDOM, SAVE or CANCEL. B backspaces; it does not universally cancel. Select CANCEL on the action row to discard. Project filename entry, INST naming and Scale naming additionally accept Start to submit; other owners need not.

**Asset browser:** Up/Down chooses an entry; A opens a folder or selects a file; B goes up a folder, then closes at the browser root. Left selects the first row. Y refreshes, except when an owning scene deliberately uses Y for its own menu. In multiple-selection mode A toggles files, Select+B anchors/completes a range, and Start confirms the selection unless the owner assigns it to audition. INST uses Select+Start to confirm multiple samples because plain Start previews.

**Tag and colour picker:** D-pad chooses colour/category; A changes the draft. B applies and closes. Select cancels. Choosing the same category again removes it. This unusual B-to-apply rule also matters for macro colours.

**Radial tools:** Hold Y, choose a direction, then release Y to execute. Song and Synth toolkits open after a short hold (120 ms); a neutral release closes. Their A/B presses do not confirm or cancel the wheel. Two short Y taps repeat an eligible previous successful command, such as Undo/Redo; scene changes clear repeat context. Other scenes use the compatibility menu and do not promise this repeat behaviour.

### Performance macro overlay

Macros change the effective sound or picture while leaving its saved base parameter intact. Moving a stick accumulates a position; centring it stops movement rather than returning the value to zero.

| Gesture in an eligible scene | Action |
| --- | --- |
| Hold L1, R1, L2 or R2 and move either stick | Move that macro's signed axes; several held identities move together |
| Move sticks with no macro button held | Move all four macros in eligible scenes |
| Hold macro button, hold B, then press A | Reset the held macro identities to zero |
| On a supported parameter, hold macro button and press A | Begin assigning an axis/depth |
| While assigning, move a stick | Choose the axis and adjust signed depth |
| While assigning, D-pad Left/Right or Up/Down | Adjust depth by 1 or 10 percentage points |
| Release A | Commit assignment depth |
| B during assignment / release the owning macro first | Cancel the unfinished assignment |
| X during assignment | Remove that axis assignment |
| Macro button + Y | Open colour picker; A chooses, B applies, Select cancels |

Assignment is available for supported INST, Synth Edit, VIS and continuous Effects parameters. A plain bumper tap can retain its scene action on release; using it in a macro chord suppresses that tap. Art Canvas and Connection do not use this macro overlay. Modal focus and Performance's held FX routing can take priority. Held macro gestures take priority over VIS camera controls; with no macro held, ordinary sticks can also reach the scene controls while updating macros.

Sources: src/application/SceneNavigation.hpp; src/main.cpp input routing; src/input/InputMapper.cpp; src/application/NameEditor.cpp; src/application/AssetBrowser.cpp; src/application/SideMenu.hpp; src/application/Dialog.cpp; src/application/TagSelectionDialog.hpp; src/application/TriggerMacroController.hpp; docs/trigger-macros.md.

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_COMMON.md`
- `docs/user-library.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

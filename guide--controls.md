# Controls and navigation

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

**A + Right** means hold A and press Right. **A, A** means two taps. Press order matters: **Select then B** can begin a selection, while **B then Select** can mute a lane. Release order also matters in some performance gestures.

| Control | Usual role |
| --- | --- |
| D-pad | Move focus or selection |
| A | Insert, choose or confirm |
| A + directions | Edit a focused value |
| B | Contextual back, delete, copy or cancel; check the scene |
| X | Contextual TEMP or tools |
| Y | Contextual tools/menu |
| Select + direction | Move to an adjacent scene |
| MENU + direction | Scene navigation where a dedicated MENU button is available |
| Start | Transport outside dialogs that assign it another action |
| Select + Y | Undo where supported |
| Select + R2 + Y | Redo where supported |
| Hold Select + L1 + R1, then Start | Graceful quit request |

Hold Select or MENU alone for **1.5 seconds** to open the full-screen navigation map. Directions navigate immediately. Press and release A to close on the current scene; a fresh short Select/MENU tap also closes it. A short MENU tap opens the main Resume/Quit menu. On desktop F1 or the Application/Menu key mirrors MENU; Right Shift mirrors Select, and Enter mirrors Start.

The main editing route is **Song → Chain → Roll → Phrase → INST → Table**. From Song, Up reaches Project and Down reaches Mixer. From Chain, Up reaches Groove and Down reaches Performance. INST connects upward to INST EXT and POOL, and downward to Synths and Synth Edit. Project connects upward to Art Canvas and left to Connection. Mixer connects left to VIS and down to Effects. Compositor sits left of Song.

The map is contextual. An empty Song cell cannot enter Chain. A Phrase synth or visual reference can lead directly to its editor. Tables opened from synths or visuals return to their source. Navigation normally keeps playback running.

**Menus:** in the shared radial, hold Y, choose a direction, then release Y to execute. Returning to the centre before release chooses nothing. Some overlays, particularly Sample Edit, have their own radial rules. In a text keyboard, B backspaces; choose the displayed CANCEL action to abandon text. In the tag/colour picker, B applies and Select cancels.

**File browsers:** A enters a folder or selects a supported file; B goes to the parent and cancels at the root. Y refreshes. Select+X shows matching/all files, but unsupported files remain unselectable. Art Canvas browsers use R1 to switch User/Factory.

## What should be here

| Documentation still to add |
| --- |
| A current-build illustrated walkthrough with visible button order and the expected result. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_COMMON.md`
- `CONTROLS.md`
- `docs/user-library.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

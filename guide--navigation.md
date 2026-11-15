# Navigation map and MENU

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Hold the dedicated hardware **MENU** button and press a direction to use the
existing Select+direction scene navigation. On desktop, **F1** or the keyboard
Application/Menu key mirrors hardware MENU. Right Shift remains Select; Y
(keyboard A) remains the contextual menu. MENU does not alias Select for editing,
undo, transport or quit chords.

Hold either Select or MENU alone for **1.5 seconds** to open the full-screen map.
A direction or other button/analogue action cancels activation for that hold.
Short Select taps retain their scene behavior, including Art Canvas preview.
A short hardware MENU tap opens the main menu on release, from any scene. Up/Down selects Resume or Quit; A confirms, B resumes, and another MENU tap closes it. Quit opens a cancel-first confirmation, warning about unsaved project/artwork edits. Cancel returns to the main menu. Existing live-file flushing and preference persistence run on confirmed exit; no project Save is added. USB storage must be disconnected before quitting. Audio continues while the overlay owns scene input. The shared centred dialog uses the existing 640x480 logical display scaling, with a translucent background dim.

In the map:

- D-pad/arrows perform the existing scene navigation immediately, including slide timing.
- The selection outline follows the application's active scene.
- Press and release A (keyboard X) to confirm the current scene and close the dialog.
  Pressing A alone keeps the overlay open.
- B has no map action.
- A fresh Select/MENU short tap also dismisses the overlay.
- Releasing the button that opened the map leaves it open.

The map is a dialog over live navigation, with no separate destination selection,
queued route or rollback. Full names and spatial positions come from the shared
scene model. Placeholder nodes are omitted. Context-sensitive Phrase-to-synth/visual
routes, Synth Editor return routes, empty Song cells and exhausted Phrase/Chain
pools retain the existing navigation restrictions. Each direction uses the normal
editor context handoff immediately; dismissal keeps the current scene.

Existing dialogs retain input priority; a hold cannot open the map over a modal
editor. Opening/closing consumes held inputs through release so they cannot become
editor repeats. Focus loss/device removal cancels the overlay and input holds.
Timing uses SDL's monotonic milliseconds in InputMapper, not frame counts.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/menu-navigation.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

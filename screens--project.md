# Project

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Create an explicit checkpoint. From Song use Select+Up, focus Save and press A. Choose the destination/new filename, submit the keyboard SAVE action, and approve replacement only if intended. Check the saved name and dirty indicator. A live CTL recovery write is not the same as this explicit CTP save.

## Screen controls and behaviour

Project keeps the document-level work together: name, tempo, global scale, theme, files and supporting utilities. Use it when you want to save the piece or change a setting that affects more than one pattern.

Enter with Select+Up from Song. Select+Down returns; Left reaches Connection, Right Groove and Up Art Canvas.

| Button or combination | Result |
| --- | --- |
| D-pad Up/Down | Select a row |
| D-pad Left/Right | Select an action within the row |
| A | Open the selected supported action |
| A + Left/Right on TEMPO | Change by one BPM |
| A + Up/Down on TEMPO | Change by ten BPM |
| A + Left/Right on SCALE | Select the global scale slot |
| A + Up/Down on SCALE | Change that scale's root |
| Hold Y, Down, release Y | Open Timer |
| Hold Y, Down+Left, release Y | Open Creator Identity |
| Hold Y, Down+Right, release Y | Open Project preset tools |

EXPORT > PACK writes a portable project folder under Exports/Project-N. Render and Bundle remain unavailable placeholders. Use Art Canvas for cover artwork and Groove for timing patterns; see the Broadcast guide for PROJECT publishing and sending workflows.

### Files and preview

On PROJECT choose the displayed Save, Load or New action. The file browser uses the shared browser controls. SAVE opens a destination browser; choose a new filename entry or an existing file. Existing files require overwrite confirmation. New and Load can ask about replacing the current dirty document.

In LOAD, L1 selects PROJECTS and R1 selects RECEIVED. Start previews the highlighted project without loading it as the working document. Moving the selection, changing source or leaving stops preview. A loads the chosen project. In filename/folder entry Start submits; B is backspace, so use CANCEL to abandon naming.

### Theme selection and editing

THEME offers selection and editing. The picker uses Up/Down, A and B. Theme Edit is a draft: changing its RGB fields does not immediately replace the active theme.

| Theme Edit control | Result |
| --- | --- |
| D-pad | Select colour role and R/G/B channel |
| A + Left/Right | Adjust channel by one |
| A + Up/Down | Adjust channel by sixteen |
| A + B | Reset the selected field |
| Select + B, then D-pad | Select a rectangle of colour channels |
| B with a selection | Copy it |
| Select + A | Paste compatible colour values |
| Select + Y | Undo a local theme edit |
| Start | Apply the draft to the session and close |
| Y, or A on SAVE | Open theme-file save flow |
| B without selection | Close without applying the draft |

A theme file save and a session-only application are different outcomes. Handle the filename and overwrite dialogs explicitly.

### Data and history

A on DATA opens the document breakdown. Up/Down inspects categories; Left/Right chooses CLOSE or CLEAR UNUSED; A activates; B closes. CLEAR UNUSED has its own cancel-first confirmation. Its message states that it removes unused records, stops playback and clears undo history. It does not delete shared source files.

A on HISTORY opens local file-history evidence when available. Up/Down chooses an event; L1/R1 jumps three events; Left/Right selects a participant; A opens that participant's available identity card. B closes the card, then B closes history. This is evidence about the work, not an undo list or a guarantee of complete history.

### Timer

Choose an interval with A to open the dropdown, Up/Down to select, A to accept or B to cancel. In the main timer dialog Up focuses the interval when stopped; Down moves to buttons; Left/Right chooses START/STOP or CLOSE; A activates; B closes. Starting closes the dialog while the timer continues. The interval is locked while running.

### Creator Identity

The Project radial opens identity creation, viewing and editing. Up/Down chooses menu items or profile fields; A opens/activates; B returns or cancels the current stage. On bottom action buttons use Left/Right to choose and A to activate.

Text entry uses the shared keyboard. Passphrase entry disables RANDOM. In guidelines, Up/Down scrolls; Left/Right chooses agreement, accept or cancel; A toggles agreement or activates the selected action. Reading guidelines alone does not create an identity.

Avatar editing uses Art Canvas. Select+Start applies the avatar to the draft card; Select+Y abandons that avatar edit. Start's menu also offers USE ON CARD. Applying an avatar is not the final identity save: complete preview and acceptance afterward.

### USB Transfer

A on USB opens selective Mass Storage staging. PREPARING and EJECTING are busy states and ignore input. At READY, first eject the device from the connected computer, then press A on EJECT. At COMPLETE, or an error after the share has been released, A on CLOSE or B closes the dialog. Do not treat cable removal as completion. This is neither MTP nor a whole-library mirror. Windows uses a mock flow, not an actual exported USB device; physical application/helper acceptance remains outstanding.

## What should be here

| Documentation still to add |
| --- |
| An annotated Project screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_PROJECT_MIX.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

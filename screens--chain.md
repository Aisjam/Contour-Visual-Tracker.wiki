# Chain

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Build a two-Phrase sequence. Start on a valid Song assignment, enter Chain with Select+Right, and double-tap A on the first Phrase-ID field to allocate an empty Phrase. Move to another slot and allocate a second. Use transpose for a variation that should share note data; clone the Phrase when the notes themselves must differ. Start auditions the Chain context.

## Screen controls and behaviour

Chain orders Phrase references and their transpose values. The displayed lane can resolve to its nearest earlier Song assignment. Editing that displayed Chain does not fill a blank Song cell automatically.

Navigation: Select + Left returns to Song at the current context; Right opens Roll; Up opens Groove; Down opens Performance.

| Gesture | Result |
| --- | --- |
| Left/Right | Visit Phrase ID, transpose, then the next slot. Empty slots have only an ID stop. |
| Up/Down | Change lane, keeping a valid slot/subfield. |
| Hold B + Left/Right | Visit the previous/next Song position, including gaps; show Song overview while B is held. |
| B + Up/Down | Change lane at the same Song position. |
| A | Insert the remembered Phrase. With no current or earlier Chain, the first A creates the empty Chain only. |
| A + Left/Right | Edit Phrase ID or transpose by one. |
| A + Up/Down | Edit ID by hexadecimal 10; transpose by decimal 10. |
| A,A | Allocate an unused empty Phrase on an ID field. |
| A + B | Clear the reference; on transpose, reset it to zero. |
| Select then B | Start whole-slot selection and arm clone. |
| D-pad after releasing modifiers | Extend the slot/lane rectangle; doing this disarms cloning. |
| B in selection | Copy Phrase IDs and transpose, then exit selection. |
| A + B in selection | Copy and clear references, then exit. |
| Select + A | Paste, rejecting a block beyond slot F or the active lane bounds. |
| Select+B, release both, tap/release A | Clone the full Phrase to a new ID, retaining this slot's transpose. |
| Hold B, press Select | Momentary mute; release B first to latch, or Select first to restore. |
| Hold B, press Start | Momentary solo; release B first to latch, or Start first to restore. |

B alone does not delete. Clearing a reference does not free the Phrase from its pool. The Song overview stays open until B is released. Its centre shows the resolved assignments; arrows indicate positions outside the visible window or a blocked boundary.

The compatibility radial exposes Pattern Fill at upper-left and pattern presets at lower-right. Presets use the current selection; without one, the application supplies the selected lane's whole Chain span. Chain has no separate ordinary-edit TEMP/history implementation; do not infer one from the shared radial artwork. Fill uses its transaction history.

## What should be here

| Documentation still to add |
| --- |
| An annotated Chain screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_TRACKER.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

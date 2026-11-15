# Art Canvas

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Draw and save linked artwork. Open from Project with Select+Up, choose a glyph/colour with shoulders, and paint with A. Use a second layer for a separate element. Start opens File → Save/Save As. Keep the linked CTB at its relative location. Export PNG makes a rendered image; it does not replace the editable CTG.

## Screen controls and behaviour

Art Canvas creates tile artwork for covers and identity images. Four layers let you place a foreground detail over a background without erasing it. Drawing changes the artwork document. ATTACH ARTCOVER is the separate action that links saved artwork to a music project.

Enter with Select + Up from Project, or twice from Song. Select + Down returns to Project; Select + Right opens Scale. Navigating away keeps the artwork open. This scene hides the normal HUD to make room for the canvas. Start opens its side menu rather than starting music. A short Select tap toggles artwork preview; it does not change audio playback.

| Gesture | Result |
| --- | --- |
| D-pad | Move one tile. |
| A; hold A + D-pad | Stamp; draw a continuous pencil stroke. |
| B; hold B + D-pad | Erase the active layer; erase continuously. |
| Release A/B | End the stroke, keeping it as one undo step. |
| Hold X + Up/Down | Choose the layer above/below. |
| Tap/release L1/R1 | Previous/next glyph. |
| Tap/release L2/R2 | Previous/next foreground colour. |
| Hold a shoulder for 350 ms | Open its glyph/palette grid; D-pad selects and shoulder release commits. |
| Right stick / left stick | Open and navigate glyph / palette selector. |
| Select+B | Anchor a rectangular selection; repeat to cancel. |
| D-pad in selection | Extend the rectangle. |
| A in selection | Copy it and keep selecting. |
| B in selection | Copy and exit, without erasing. |
| Select+A | Sample the active layer's tile/colour and return to Pencil. |
| Select+Y / Select+R2+Y | Undo / redo available artwork history. |
| Select tap | Toggle preview and editing chrome. |
| Start | Open File/Canvas/layer tools. |

Stick selectors close after one second without navigation. D-pad closes a stick selector and moves the canvas once; return the stick to neutral before reopening it. A shoulder-held selector keeps D-pad navigation inside the selector. In the glyph grid, A on a bank heading or Y folds/unfolds it; Left/Right folds/unfolds headings and L2/R2 jumps between headings.

### Drawing tools and selection

Hold Y, choose a direction, then release Y. Current source positions are Up Pencil, upper-right Line, Right Redo, lower-right Fill, Down Selection, lower-left Shapes, Left Undo and upper-left More Tools. These positions supersede the older clockwise list in `docs/art-canvas.md`.

Line and shape tools use A to anchor, D-pad to position the endpoint and A again to commit. B cancels an unfinished shape. Shapes offers rectangle, filled rectangle, ellipse and filled ellipse. Fill offers flood glyph, flood colour, replace glyph and replace colour.

Selection tools contain SELECT/CANCEL, COPY, CUT, PASTE, DELETE, MOVE, DUPLICATE, MIRROR HORIZONTAL, MIRROR VERTICAL and ROTATE 90. Move/duplicate show a preview: move it with D-pad, commit with A or cancel with B. Transformations rearrange tile cells, not the pixels inside each glyph. Transparent copied cells replace their destination cells and expose lower layers. Out-of-canvas cells are clipped.

### File, canvas and layer dialogs

Start opens File, Canvas, Background, Layers, Replace Palette, Remap Colours and Generators. Identity-avatar editing adds its application action, such as Use on Card. Applying artwork to that draft still requires the identity workflow's final acceptance/save.

| Menu | Available actions and consequence |
| --- | --- |
| File | New Artwork, Open Artwork, Save, Save As, Export PNG, Close Artwork, Return to Project and Attach Artcover. |
| Canvas | Fit, native 1×, 2×/3×/4×, grid, sidebar, document background and brush-cell background. |
| Active Layer | Move Up/Down, Show/Hide, Lock/Unlock, Clear and Rename. |
| Replace Palette | Load an artwork palette from CTT; application chrome keeps its own theme. |
| Remap Colours | Choose source and destination roles; locked layers are skipped. |
| Export PNG | Native, 2× nearest or 4× nearest; visible artwork and transparency are exported without editing overlays. |

New Artwork lists named sizes. Up/Down chooses, A creates, B cancels. Custom opens Tile X/Tile Y: Left/Right chooses the dimension, Up/Down adjusts it, A creates and B cancels. Limits are 1–128 tiles per side and 8192 total tiles. These are tiles: ID Image is 16 × 16 tiles, or 192 × 192 native pixels.

New/Open/Close and application exit can require discard confirmation. Save As and existing PNG destinations require replacement confirmation. The name keyboard uses its explicit save/cancel actions; B removes a character. A button that closes a modal must be released before it can begin a drawing stroke.

Normal Save writes linked CTG artwork with a relative shared-bank reference. It does not duplicate the bank's glyph masks. Attach Artcover requires a saved eligible artwork in the artwork library, then the music project must also be saved to retain the link. Failed file operations keep the current document open and show an error.

### NFT: New Face Type

Open Start → Generators → NFT. Release the A press used to enter the dialog before starting another action.

1. Press Up to focus the face preview.
2. Hold A to generate faces continuously. Release A to freeze the exact face and theme you see.
3. Left focuses Cancel. Right, or Down, focuses Confirm. Press and release A on the chosen action; B cancels.
4. If the canvas is a different size, use Up/Down to choose Resize to 16×16 Tiles, Keep Size/Centre Face or Cancel, then A. B returns from this size choice to the frozen preview.

Confirmation replaces the centred region across all four layers, including transparent cells, and applies the generated face's palette. Keep Size centres and clips rather than resampling. Locked layers must be unlocked first. Successful insertion is one undo step; cancellation leaves the artwork unchanged. Missing components or incompatible shared-bank tiles report an error before applying.

## What should be here

| Documentation still to add |
| --- |
| An annotated Art Canvas screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_VISUAL.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

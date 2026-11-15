# Compositor

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Check layering. Sequence two visual instruments on different lanes, then open Compositor with Select+Left from Song. Lower-numbered lanes appear on top. Use a mask/Cut or transparent artwork to expose the lower layer. Return with Select+Right; navigation itself does not stop transport.

## Screen controls and behaviour

Compositor displays the combined sequenced visual lanes without the editing HUD. Use it to see the composition as an audience would while the Song supplies visual events. It is a display scene with shared navigation/transport, not another visual parameter editor.

Enter with Select + Left from Song or Song's radial Down action. Select + Right returns to Song; Select + Down opens VIS; Select + Up opens Connection. Start uses the shared Song-context playback path. Navigation itself does not stop the arrangement. Shared macro input can still apply, so passive display does not mean every controller input is disabled.

Layers render from T12 towards T01: lower-numbered lanes are on top. Transparent gaps and alpha-cut holes reveal lower lanes; opaque visual backgrounds cover them. Painted glyph pixels are fully opaque. Legacy saved opacity/blend values do not establish adjustable blended output in the current compositor. The scene has no separate drawing tools, matrix, file dialog or radial editor.

## What should be here

| Documentation still to add |
| --- |
| An annotated Compositor screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_VISUAL.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

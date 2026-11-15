# Saving, dependencies and recovery

[Home](Home) · [Section index](project--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## Make a deliberate save

Open Project from Song with Select+Up, choose Save, select a destination and complete the name/overwrite dialog. CTP is the explicit save point. Save As makes another named project; ordinary Save does not publish it.

## Live recovery and backups

The persistence service writes a bound sibling CTL after the document has been idle following an edit (the documented debounce is 500 ms). This does not clear the explicit-save dirty indicator. Opening CTP prefers a valid compatible bound CTL and otherwise falls back to CTP. A stale live file from a replaced project must not be treated as that project’s new content.

Meaningful projects receive indexed backups after ten elapsed minutes and on close when needed. The normal browser hides `_Backup` and CTL. To recover a backup, copy the chosen backup CTP into a normal project folder, then open it through Project. Keep an untouched copy while checking it. Externally renaming a CTP can invalidate its live-file binding; make an explicit save under the new name.

## What travels with a project

The normal library is `data` beside the executable, or the configured content root. Project files use relative asset references. Bring the referenced samples, artwork and shared glyph banks along at their relative locations. PACK is an explicit operation for embedded instrument PCM; an ordinary CTP save does not silently embed every external file. Synth patches use CTS; visual presets CTV; neither is a full replacement for the project’s allocation, Table assignment and arrangement.

## Which recovery tool to use

| Tool | Purpose | Limits |
| --- | --- | --- |
| Undo/redo | Reverse supported editor transactions | Bounded and context/revision dependent |
| TEMP | Local experimentation checkpoint | Scene-specific; not a durable project version |
| CTL | Latest bound living document | Not the deliberate shareable save point |
| CTP Save/Save As | Deliberate named checkpoint | External assets remain dependencies unless explicitly packed |
| Indexed backup | Recover an earlier document state | Restore referenced assets as needed |

Application version and file schema are separate. The inspected application source is 0.0.1-alpha with project evolution through v62; do not infer backwards compatibility from the application version string. Older files are migrated through supported readers, while an older executable can reject newer schemas.

## What should be here

| Documentation still to add |
| --- |
| A recorded interrupted-save recovery exercise, tested backup restoration and a portable project checklist. |

## Evidence and verification

Repository sources used for this page:

- `docs/live-project-persistence.md`
- `docs/user-library.md`
- `docs/file-formats/project-v62.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

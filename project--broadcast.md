# Broadcast and Send Song

[Home](Home) · [Section index](project--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## Send Song from Project

Project > PROJECT > PUBLISH opens SEND SONG, a modal review over the HUD and
navigation. Opening it does not export. Use D-pad to select controls and A to
edit the title, cover, genre, content rating, contributor roles, or package list.
B cancels the current child editor, or cancels the review without committing.

EDIT ART uses the existing Art Canvas. Select+Start or its USE AS COVER action
returns the edited cover to the draft; Select+Y discards the artwork edit.
Known signed CTIDs from `Identities/` are offered by + ADD. The primary creator
and inherited signed credits cannot be removed or reassigned. Other credits
are explicitly proposed, using the existing Creator/Collaborator/Editor/Performer/
Remixer roles. Missing identity or unavailable attribution evidence blocks Save.

OK / SAVE prepares the current draft and required resources into
`Send/Song/<sanitized title>/`, choosing a suffix when the name already exists.
The signed public CTID, cover, classification, proposed credits and available
shareable provenance evidence are embedded in the project. Broadcast reads the
same existing manifest and resolves the named folder through a local index.
Saving never starts broadcasting. The size is labelled an estimate during review
and becomes the exact sum of transferred file bytes after Save; it excludes
local index/manifest overhead. A focuses PACKAGE to inspect its resources.

The original project file is unchanged. Successful preparation commits the title
and release metadata to the working document and marks it dirty. Cancel and failed
preparation do not commit draft edits. Existing signatures are preserved; this
screen does not create a new creative signature or confirm another contributor.
See CTP/CTL v54 and named Send storage (repository reference: `file-formats/project-v54.md`).

EXPORT > PACK remains the separate portable-folder export under `Exports/Project-N`.
Render and Bundle remain unavailable Export placeholders.

From Project, hold Select and press Left to enter Connection. A selects Broadcast,
opens CONT and starts the connection flow. A locked Creator Identity needs its
passphrase once per application session. Wi-Fi setup is automatic on supported
Linux builds; see wireless handoff (repository reference: `wireless-handoff.md`) for Bluetooth prerequisites
and validation status. Y opens settings or Stop Broadcast. Auto Receive must be
enabled to accept files. Background discovery controls whether leaving Connection
keeps the worker running. Relay remains reserved and is not implemented.

Y opens the Connection menu: CONT Terminal, Publish Library, Publish Content,
View Send and Browse Received. In a publication browser, Y offers Broadcast,
Update Broadcast, Remove Broadcast and View Send. START publishes a selection.
Published entries have a B marker. Publishing copies the source and supported
dependencies into Send; updates are explicit and originals remain untouched.
Removing a publication stops advertising it; immutable copies are retained for
in-flight transfers. Received content is browsed explicitly and never auto-imported.

The worker performs Bluetooth discovery and encrypted Wi-Fi handoff on Linux
(LAN discovery on Windows), TLS 1.3 plus channel-bound Creator Identity
authentication, manifest comparison, resumable transfers and SHA-256 verification.
It enforces receive/package and storage budgets. Playback slows chunk processing;
low battery pauses encounters. The audio callback performs no networking or file I/O.
CONT fills the screen above scene titles, the track monitor and navigation, with
its boxed header at the top left. Its menus and identity prompt remain above the
terminal. CONT consumes real events, with ten shuffled messages per state and persistent
progress rows. See protocol and storage (repository reference: `broadcast-protocol.md`) for precise limits.

Broadcast automatically exchanges signed public CTID profiles with updated peers.
The authenticated profile supplies the name even when no files are published; no
manual public CTID export is required. Older peers retain their existing behavior.

Device preferences remain separate from CTP music data. The Connection editor owns
logical settings controls; the scene owns menus and presentation. Application
services own publication and worker lifecycle, portable networking code owns the
protocol, and SDL adapters own sockets and discovery.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/broadcast.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

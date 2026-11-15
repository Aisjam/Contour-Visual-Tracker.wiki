# Creator identity

[Home](Home) · [Section index](project--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

Creator Identity is optional. Project → hold Y → southwest **IDENTITY** → release Y
opens a Project-owned overlay, not a new navigator scene. The existing six menu
positions keep their commands. No Groups, discovery, trading, provenance or
project signing is implemented by this milestone.

## Controller workflow

Community Guidelines are available from the introduction before creation and as
the last entry in the registered Creator Identity menu. Reading them from these
menus requires no agreement or profile save; A/B returns to the menu. Creation
still requires explicit agreement after preview. Identity menus use the normal
application font and project theme; the personal theme applies only to the card
and avatar artwork, including when editing the avatar.

Choose Create Identity to see a live card preview on the left and editable values
on the right. Enter a display name and optional bio, location or HTTPS host, edit
the avatar and choose a theme. Untouched optional fields stay blank; editing an
optional field includes its value in the public profile, and clearing it removes
it. Existing encrypted private values remain private unless that field is edited.
Alias and separate sharing switches are omitted from the form; existing aliases
remain compatible. Discoverable starts off. Use Up/Down to select fields and the
bottom Cancel/Continue toolkit buttons, or Left/Right between those buttons.
Continue to preview the card, read the guidelines, explicitly
check agreement, then choose Accept and Create ID. Enter and repeat a backup
passphrase of at least 12 characters. No permanent keys are generated before
this confirmation. Cancel leaves no registered identity.

In the guidelines, Up/Down scrolls and Left/Right selects the checkbox, Accept
or Cancel. Agreement starts unchecked every time. The complete supplied prose
is displayed with toolkit section headings, separated paragraphs, a scroll
indicator and focused agreement/accept/cancel controls. Markdown emphasis markers
are presentation only. The signed
acceptance hash covers the exact UTF-8 `guidelinesText` constant, including its
heading, Markdown emphasis and LF separators, without a terminal newline.
Guidelines version 1 is independent of CTID schema 1 and profile revision.

The avatar uses the existing Art Canvas and its controller glyph/palette,
layer and selection/copy/paste controls. Start opens the menu, where USE ON CARD
applies the avatar to the identity draft. Select+Start is the equivalent shortcut;
finish Preview / Continue and Accept and Save to persist the updated card.
Select+Y discards the avatar edit. Existing Art Canvas file commands can open
authored CTG artwork. Apply requires a 16×16 canvas, four ordinary layers,
transparent background and a single 8px or 12px mask resolution. Merged stacks
and cell backgrounds are rejected explicitly rather than silently flattened.
The profile embeds a portable CTB, not a path into the owner's glyph library.

Edit / Privacy unlocks the encrypted identity. A save increments the signed
profile revision without replacing its permanent key or ID. The existing name
keyboard is reused, with masked passphrase entry and its noncryptographic
Random action disabled for credentials. Current UI entry is limited to 32
characters per field and one HTTPS host; the codec supports the larger limits
below and eight complete URLs. Clear Optional Info clears alias, bio, location
and links in the draft. Cancel discards unsaved profile changes.

## Card artwork and themes

`Asset/Identity/ID/User ID.ctg` and `User ID.txt` are byte-for-byte copies of the
supplied files. The unchanged relative `../Default_12.ctb` link resolves against
the bundled shared bank. Edit the CTG and programmer companion through Glyph
Editor and rebuild to stage changes. No replacement artwork is generated.

The shared programmer metadata parser now lives in `core/graphics`, with the
old editor include retained as a compatibility wrapper. IdentityCard uses
GlyphRenderer and the eight parsed glyph-local xywh rectangles:

| Region | x | y | width | height |
|---|---:|---:|---:|---:|
| Avatar | 3 | 4 | 16 | 16 |
| display_name | 3 | 21 | 15 | 1 |
| feature_group_ID | 3 | 22 | 15 | 1 |
| creator_id | 6 | 28 | 8 | 2 |
| created_at | 15 | 27 | 4 | 1 |
| location | 3 | 27 | 11 | 1 |
| bio | 3 | 23 | 15 | 3 |
| version | 16 | 28 | 3 | 2 |

Text and avatar drawing is clipped to each region. The short recognition ID
shows 16 hexadecimal characters; Full ID / Details shows all 64. Creation date
uses its four-character year; Details includes the complete UTC Unix timestamp.
Revision displays `R` followed by the public revision, clipped if necessary.
Unregistered previews say PENDING. The featured Group field remains `--`;
Group references never imply membership.

The embedded strict CTT v5 palette supplies all 32 semantic roles, including
avatar, frame and background. GlyphRenderer has an explicit opt-in canvas theme
override; ordinary artwork rendering is unchanged. Card palette selection
checks primary contrast against background/surface and secondary contrast
against surface; inadequate or invalid palettes use the standard Shiro palette.
The global ThemeManager is never replaced. A malformed signed profile is
rejected rather than silently rewritten to a different signed payload.

No authored standalone identity radial icon was found in the supplied files or
runtime artwork; this entry currently uses the shared renderer's `ID` text icon.

## What should be here

| Documentation still to add |
| --- |
| Annotated current-build screenshots and a recorded controller walkthrough for this topic. |

## Evidence and verification

Repository sources used for this page:

- `docs/creator-identity.md`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

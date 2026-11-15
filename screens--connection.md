# Connection

[Home](Home) · [Section index](screens--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

## A first task

Review before exchanging. Open from Project with Select+Left, choose TRADE and establish a supported peer session. Add files, open review with Right and inspect both offers. Confirm only the displayed offer pair; either person changing an offer invalidates approval. B cancels before completion but cannot undo committed delivery. Platform setup and hardware acceptance remain separate requirements.

## Screen controls and behaviour

Connection manages Broadcast and direct Trade. For example, choose Trade when both people should review what they are exchanging before approving it. Publishing a Broadcast and saving an ordinary project are separate actions.

Enter with Select+Left from Project or Select+Up from Compositor. Select+Right returns to Project; Select+Down opens Compositor. Connection owns Start, so it is not the normal play/pause button here.

| Control | Result |
| --- | --- |
| Up/Down on home | Choose BROADCAST or TRADE |
| A on home | Begin the chosen workflow |
| Y outside a browser | Open CONNECTION menu |
| Up/Down, A, B in menu | Choose, activate, return |
| B on CONT status | Return from terminal/status display |
| Up/Down in settings | Choose policy row |
| Left/Right in toggle settings | Set off/on |
| A in toggle settings | Toggle |
| Left/Right or A on limit rows | Change bounded receive/storage policy |
| A or Right on inactive service row | Start service/unlock flow |
| A/Left/Right on active service row | Stop service |
| B in settings | Return home |

The Y menu includes BROADCAST / CONT, PUBLISH LIBRARY, PUBLISH CONTENT, VIEW SEND, BROWSE RECEIVED, BROADCAST SETTINGS and STOP BROADCAST. Changing policy while the service is active stops it; start again to apply the new policy.

### Broadcast and credentials

The publication browser uses the common file controls. Y there opens BROADCAST ACTIONS for broadcast, update, remove or viewing the publication. Treat those actions as deliberate publication changes. The credential keyboard uses SAVE/CANCEL; B backspaces and an empty password can cancel. Unlocking the identity is not approval of every file.

Linux requires initial OS Bluetooth pairing and supported backend setup; Windows uses its LAN development path. Do not describe a discovery name as verified identity before the connection verifies it.

### Direct Trade

| Trade control | Result |
| --- | --- |
| A on verified peer invitation | Accept the peer session; does not yet approve files |
| Up/Down; A in browser | Choose/open a folder or add a file |
| B in browser | Parent folder; at root cancel trade |
| Y in browser | Switch Assets library/content-root source |
| L1/R1 | Switch browser/offer focus |
| A on a locally offered entry | Remove that bundle |
| Right / Left | Open review / return to the browser |
| L1/R1 in review | Choose your/their offer |
| Y in review | Open selected file details |
| B in details | Close details |
| A on CONFIRM below your offer | Approve the displayed offer pair |
| A on CONFIRMED | Retract approval |
| Start during preparation | Withdraw before the coordinator's commit decision |
| B | Cancel or interrupt; cannot undo completed delivery |

Changing either offer invalidates approval. Both people must approve. Completed transfer progress returns to CONT; B returns to Connection.

## What should be here

| Documentation still to add |
| --- |
| An annotated Connection screenshot, a video of the first task, and checks for cancel/undo on the target handheld. |

## Evidence and verification

Repository sources used for this page:

- `docs/_Manual/SCENES_PROJECT_MIX.md`
- `src/application/SceneNavigation.hpp`

This is a documentation/source review, not a new runtime or hardware test. Physical response, screenshots and listening examples still need verification on a recorded build.

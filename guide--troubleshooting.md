# Troubleshooting and limits

[Home](Home) · [Section index](guide--index)

Working manual · **0.0.1-alpha** · source snapshot **16 November 2026**

| Problem | First checks |
| --- | --- |
| No sound | Valid instrument and sample, supported playback type, note/velocity, mutes, DRY/send routing, output and transport context |
| Another pattern changed too | Shared Chain/Phrase reference; clone or deep-clone before making independent variations |
| Playback starts somewhere unexpected | Current scene/cursor, explicit start marker and Song's backwards initial assignment lookup |
| Lane loops early | Its contiguous Song region and Chain length; blank Song cells are boundaries |
| Cannot enter Chain | The selected Song cell must contain a valid Chain reference |
| Cannot allocate or paste | Pool capacity, synth voice budget, destination bounds and compatible field types |
| A control appears to do nothing | Unsupported/reserved command, wrong context, bypassed effect, missing prepared asset or a label for an unfinished action |
| Undo/TEMP disappeared | Context or external revision changed; use explicit saves for durable checkpoints |
| Moved project has missing content | Restore its relative samples, artwork and bank dependencies under the configured library |
| Macro does not spring back | Macro positions accumulate; use its reset chord |

Known boundaries: sample ROUND/ZONE/KIT playback is unsupported; BNK is reserved; legacy saved opacity/blend values do not control current compositor blending. An old document describing fixture meters, eight lanes as the maximum, or `Presets/VIS` as the current VIS folder is outdated. New projects have twelve lanes, normal meters are live, and VIS presets use `data/Visualiser`.

Handheld firmware controls need device-specific checks. Hardware volume routing remains unresolved, and `volumeCtrl.dge` changed brightness in an observed Contour test. This wiki provides no automatic firmware-control setup based on that name. Visible graphics or individual control captures do not establish full hardware compatibility.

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

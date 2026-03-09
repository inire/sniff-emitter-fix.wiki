# NIF Collision Material Fixes

## Background

One of the more underdiagnosed sources of intermittent crashes in Bethesda games — particularly Fallout 4 — is incorrect NIF collision material assignments and Havok layer mismatches in mesh files.

This is not a new problem, but it is a historically underfixed one. When many popular armor, clothing, and prop mods were originally created, the tooling available to authors for validating NIF correctness was limited primarily to NifSkope, which provides no systematic way to audit Havok layer assignments, BSXFlags consistency, or collision rigid body settings across a large asset set. Authors working in good faith with the tools available at the time had no practical way to catch these issues at scale.

## How These Crashes Manifest

Crashes caused by bad collision material / Havok layer data tend to be:

- **Intermittent** — not every interaction triggers the crash, typically somewhere in the 10–30% range depending on severity
- **Physics-adjacent** — crashes frequently occur on NPC death (ragdoll activation), projectile impact, or when the physics engine is reconciling many objects simultaneously
- **Misattributed** — in busy combat scenes with many scripts and NPCs active, these crashes appear in Buffout4 logs as generic `bhkRigidBody` or physics solver failures, easily attributed to script load or cell complexity rather than a specific asset

This makes them very difficult to catch through normal playtesting.

## Isolating the Problem

The most reliable way to confirm a mesh-related crash is a controlled isolation test:

1. Start a clean save with only the base game and the minimum required mods for the asset under investigation
2. Spawn a single NPC wearing or using the suspect asset in an interior cell with no other NPCs, scripts, or active triggers
3. Kill the NPC repeatedly (20+ attempts) and observe crash frequency
4. If crashes occur at a consistent rate (e.g. 1-in-4) with no other variables present, the asset itself is the likely cause

A crash rate of even 5–10% in isolation is significant — under real gameplay conditions with additional physics load, that rate compounds.

## The Fix

S'Lanter's NIF Helper (SNIFF) **Universal Fixer** operation, run in FO4 mode, addresses the specific NIF properties that cause these crashes:

- Enforces correct BSXFlags and assigns names for unnamed `NiMaterialProperty` blocks
- Updates collision rigid body settings based on correct Havok layer
- Corrects Consistency Flags — `CT_MUTABLE` for geometries using `NiGeomMorpherController` or `NiUVController`, `CT_STATIC` for everything else
- Removes controlled blocks in `NiControllerSequence` pointing to invalid targets
- Updates shader types and flags to correct values for the target game

## Pipeline Integration

For modlist-scale fixing, the recommended workflow is:

1. **Extract** — Use [bsa_nif_extractor.py](../blob/main/bsa_nif_extractor.py) to extract NIF files from BSA/BA2 archives across all mods in the list
2. **Process** — Run SNIFF Universal Fixer with FO4 game mode against the extracted NIF directory, saving the change log
3. **Review** — Check the log to identify which mods had fixes applied; spot-check modified NIFs in NifSkope for complex collision geometry
4. **Deploy** — Distribute fixed meshes as a patch mod sitting above the originals in load order

This approach is practical at scale because extraction and fixing are both non-destructive — originals are untouched and fixes are applied to copies.

## Relationship to Buffout4 Crash Logs

If you are reviewing a Buffout4 crash log and see repeated stack frames involving:

- `bhkWorld`
- `bhkRigidBody`
- `hkpWorld`
- `BSAnimationGraphManager` (when combined with ragdoll activation)

...and the crash is intermittent rather than consistent, running the suspect mod's meshes through Universal Fixer is a low-effort first step worth taking before deeper investigation.

## Notes

- This fix applies to Fallout 4 and Skyrim SE asset sets; game mode selection in SNIFF matters
- Loose file meshes (not packed in BSA/BA2) can be processed directly without the extraction step
- The change log output from Universal Fixer is useful for mod authors who want to understand specifically what was corrected in their assets
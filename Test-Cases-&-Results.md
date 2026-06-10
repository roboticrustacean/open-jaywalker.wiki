# Test Cases & Results

This page documents how Open Jaywalker is validated: the automated unit-test
suite that guards the shipped contract, the manual in-Blender runbooks that
confirm the end-to-end behaviour, and the fixtures used. For *how* the pipeline
works, see [[Architecture]] and [[Skeleton Classification Rules]].

> The pipeline's classification and build logic is **pure Python**, so almost all
> of it is unit-tested without Blender. Only the parts that touch `bpy` (live
> inspection and the in-scene build) need a Blender session — those are covered by
> the runbooks in §3.

---

## 1. Running the tests

The automated suite runs in any Python environment (no Blender required):

```bash
python -m unittest discover tests
```

**Current status: 390 tests, all passing.** Green is the gate before any merge.

---

## 2. Automated coverage (`tests/`)

The suite is organized by pipeline stage. Each module locks a piece of the
shipped contract.

| Module | What it guards |
| :--- | :--- |
| `test_armature_inspector_metadata.py` | Inspector extraction schema: per-bone geometry, `placement_metadata` (geometry-inferred axes / bbox), and `mesh_binding` (link type, vertex groups, weighted-vertex counts). |
| `test_phase3_classifier.py` | The classifier core: scoring, name quality, convention detection/reporting, the armature **selection cascade**, skin-weight signals, reconciliation **decision** tags, mapping preservation, and the **clean-rig** and **junk-name** benchmarks. |
| `test_structural_skeleton.py` | Name-free inference (#7): root finding, trunk extraction, symmetric branch points, spine/limb segmentation, the geometric fallback, and degenerate / real-rig cases. |
| `test_segmentation.py` | Crowd decomposition: prefix derivation, character detection, per-character views, mesh-to-character assignment, and `segment_recommended`. |
| `test_asam_human_builder.py` | The builder against a faked `bpy`: rig construction, vertex-group remap, crowd naming/fan-out, the **builder report**, and the **single-character regression** guard. |
| `test_build_runner.py` / `test_build_gate.py` | The build entry path and the headless build gate (`OPEN_JAYWALKER_AUTO_BUILD` / `--build`). |
| `test_pipeline_workflow.py` | The full inspect → classify → confirm → build orchestration. |
| `test_plan_summary.py` | The plan summary shown in the add-on panel and console. |
| `test_build_addon.py` | The add-on packaging script (`tools/build_addon.py`) → installable zip. |
| `test_addon_dev_reload.py` | Add-on hot-reload and module lifecycle state. |
| `test_addon_interface.py` | Add-on panel, user interface, and operator state. |
| `test_pipeline_paths.py` | Output-root resolution and required-input checks. |
| `test_glb_to_osgb.py` | Interop glTF-to-OSGB conversion for esmini OpenSCENARIO integration. |

### Load-bearing guarantees

A few tests encode project invariants worth calling out:

- **Single-character regression** (`SingleCharacterRegressionTests`,
  `MappingPreservationTests`, `FixtureStabilityTests`,
  `CleanRigRegressionTests`) — a normal single-character asset must be classified
  and built **unchanged** as crowd / multi-armature features land.
- **Junk-name benchmark** (`JunkNameBenchmarkTests`) — when bone names are
  meaningless, the classifier must still map core targets correctly from topology
  + geometry, with `name_quality < 0.2` and `decision == "structure_only"`.
- **Missing-intermediate benchmark** (`MissingIntermediateBenchmarkTests`) — a
  leg with no shin maps thigh → `Upper_Leg`, foot → `Foot`, and marks the absent
  `Lower_Leg` as `create_in_builder` (no stolen neighbour).
- **Selection cascade** (`ArmatureSelectionCascadeTests`,
  `MultiArmatureSelectionTests`, `SkinWeightSignalTests`) — the armature that
  actually deforms the mesh is selected, not merely the best-named one.
- **Convention detection** (`ConventionDetectionTests`,
  `ConventionReportTests`) — `biped` / `mixamo` are detected conservatively
  without false positives on Rigify/ASAM rigs.

---

## 3. Manual Blender runbooks (`tests/blender_runbook/`)

These require an interactive Blender session and are **not** discovered by
`unittest`. They confirm the contract still holds end-to-end when the JSON is
produced by the live inspector from a real scene.

| Runbook | Confirms |
| :--- | :--- |
| `runbook_mesh_deformation.py` / `_openmaterial.py` | The duplicated mesh deforms correctly on the generated ASAM rig (ASAM-named vertex groups). |
| `runbook_crowd_fanout.py` | A crowd armature fans out into one ASAM human per character. |
| `runbook_multi_armature_selection.py` | The selection cascade picks the mesh-bound armature in a multi-armature scene. |
| `runbook_reduced_source_rig.py` | Behaviour on a reduced/sparse source rig. |
| `structural_spotcheck.md` | The name-free classifier on a hand-built junk-named rig (mirrors `JunkNameBenchmarkTests` end-to-end). |

---

## 4. Fixtures (`tests/fixtures/`)

| Fixture | Role |
| :--- | :--- |
| `openmatexamplehuman` | The canonical ASAM OpenMATERIAL example human (28 bones, clean hierarchy) — the compliance reference. |
| `LowPolyCharacter4` | A real Rigify asset (metarig + 217-bone generated control rig) — the realistic, control-bone-heavy case. |
| `remy_mixamo` | A Mixamo character exercising convention auto-detection and ambiguity reporting. |
| `1000idles` | A 3ds Max Populate crowd containing 66 characters in a single armature, used to validate crowd decomposition. |

---

## 5. Downstream OpenX validation (esmini)

To confirm that generated assets are usable beyond Blender, the exported `.glb` files are validated in **esmini**, an OpenSCENARIO-compatible simulator built on OpenSceneGraph. The pipeline includes an intermediate conversion helper (`glb_to_osgb`) to bridge glTF output to `.osgb` format, ensuring loadability and interoperability without parse errors in downstream OpenX tooling.

The historical inspector logs for these two fixtures are preserved in the
[appendix](#appendix-historical-inspector-logs) below.

---

## Appendix: historical inspector logs

> These are the original Phase-2 validation logs from the armature inspector,
> kept for reference. They predate the classifier/builder stages; the structures
> shown still match the fixtures above.

### Test Case 1 — OpenMATERIAL example human

A simple humanoid skeleton provided by OpenMATERIAL, matching the canonical
structure in the OpenMATERIAL Human specification.

| Property | Value |
|---|---|
| Armature name | Armature |
| Total bones | 28 |

```
[1/1]
Armature: Armature
  Total bones: 28
  Hierarchy:
    - Root
      - Hip
        - Lower_Spine
          - Upper_Spine
            - Neck
              - Head
                - Eye_Left
                - Eye_Right
            - Shoulder_Left
              - Upper_Arm_Left
                - Lower_Arm_Left
                  - Hand_Left
                    - Full_Fingers_Left
                    - Full_Thumb_Left
            - Shoulder_Right
              - Upper_Arm_Right
                - Lower_Arm_Right
                  - Hand_Right
                    - Full_Fingers_Right
                    - Full_Thumb_Right
        - Upper_Leg_Left
          - Lower_Leg_Left
            - Foot_Left
              - Full_Toes_Left
        - Upper_Leg_Right
          - Lower_Leg_Right
            - Foot_Right
              - Full_Toes_Right
```

### Test Case 2 — Rigify human character

A rig generated with Blender's Rigify system. The scene contains both a clean
`metarig` (27 bones) and the full generated `rig` (217 bones) packed with
control / IK / FK / mechanism / visualization bones — the realistic case the
classifier's role down-weighting and name-free structural inference are built to
handle.

| Armature | Total bones |
|---|---|
| `metarig` | 27 |
| `rig` | 217 |

| Prefix | Meaning |
|---|---|
| `DEF-` | Deformation bones (affect mesh) |
| `ORG-` | Original bones used during rig generation |
| `MCH-` | Mechanism bones used internally by the rig |
| `VIS_` | Visualization helper bones |
| `IK` / `FK` | Inverse / forward kinematics control bones |

Only the `DEF-*` bones drive the mesh; the rest are filtered or down-weighted in
later stages (see [[Skeleton Classification Rules]] §3, §5).

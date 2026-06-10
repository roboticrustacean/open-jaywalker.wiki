# Architecture & Design

This page describes how the Open Jaywalker pipeline is put together: the stages
data flows through, the report contracts each stage reads and writes, the
canonical extraction schema, a reference for the Blender armature data model the
inspector reads from, and how the pipeline ships as an installable Blender
add-on.

It is a capstone reference. Where it documents data shapes, the
[source](https://github.com/roboticrustacean/open-jaywalker) and the project
tests are the ground truth; this page summarizes them. See also
[[Skeleton Classification Rules]] for how the classifier maps bones onto the
ASAM core skeleton, and [[Standards and Compliance]] for the target spec.

---

## 1. Overview

Open Jaywalker is a deterministic, rule-based converter. It takes an arbitrary
off-the-shelf humanoid rig — any rigging convention (Rigify, 3ds Max Biped,
Mixamo, …), single-character or crowd — and produces an
[ASAM OpenMATERIAL](https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html)-compliant
human: both the rig **and** the skinned mesh, correct and self-consistent.

The pipeline is built from three stages plus a thin UI/automation layer:

| Stage | Module | Runtime | Reads | Writes |
| :--- | :--- | :--- | :--- | :--- |
| **1. Armature Inspector** | `src/armature_inspector/` | Blender (`bpy`) | the open `.blend` scene | `<armature>_all.json`, `<armature>_filtered.json` |
| **2. Classifier** | `src/phase3_classifier/` | pure Python | the inspector JSON | `classifier_report.json`, `build_plan.json` |
| **3. ASAM Human Builder** | `src/asam_human_builder/` | Blender (`bpy`) | `build_plan.json` (+ `classifier_report.json`) | `builder_report.json`, generated rig + mesh in-scene |

Stage 2 is deliberately pure Python (no `bpy`): it can run in any Python
environment, is fully unit-testable, and contains all the classification logic.
Stages 1 and 3 are the only parts that touch Blender.

Everything downstream of the assets — gait, locomotion, pedestrian behaviour,
scenarios — is **out of scope**. That is the responsibility of the OpenX tooling
(OSI / OpenSCENARIO) that consumes the produced assets.

---

## 2. Pipeline data flow

```mermaid
flowchart TD
    A["Humanoid .blend<br/>(arbitrary rig)"] --> B["Stage 1: Armature Inspector<br/>(Blender / bpy)"]
    B --> C["&lt;armature&gt;_all.json<br/>&lt;armature&gt;_filtered.json<br/><i>extraction schema</i>"]
    C --> D["Stage 2: Classifier<br/>(pure Python)"]
    D --> E["classifier_report.json<br/><i>mapping + why</i>"]
    D --> F["build_plan.json<br/><i>build recipe</i>"]
    F --> G["Stage 3: ASAM Human Builder<br/>(Blender / bpy)"]
    E -.audit.-> G
    G --> H["builder_report.json<br/><i>what was built</i>"]
    G --> I["Generated ASAM human<br/>Grp_Root → Armature → 28 core bones<br/>+ duplicated skinned mesh"]

    subgraph entry["Entry points"]
        UI["Add-on N-panel<br/>Run → summary → Build"]
        HL["Headless main.py<br/>--build / OPEN_JAYWALKER_AUTO_BUILD"]
    end
    entry -.drives.-> B
```

**Stage 1 — Armature Inspector** (`inspector.py`). Detects every armature in the
scene (`bpy.data.objects` where `type == 'ARMATURE'`), and for each one exports
two JSON files into the asset's output folder: `<armature>_all.json` (every
bone) and `<armature>_filtered.json` (`DEF-*` deformation bones only, when the
rig uses that prefix; otherwise identical to `_all`). When no armature object is
found, it falls back to a full scene diagnostic dump (objects, collections,
armature datablocks, object parent–child trees) to help diagnose Empty/node
hierarchies. The output root defaults to `<repo>/output/` and is configurable
with `OPEN_JAYWALKER_OUTPUT_ROOT`.

**Stage 2 — Classifier** (`classifier.py`). Discovers the inspector JSON in an
asset folder, builds one report per armature, ranks them, and selects a
**primary armature** to build from (the selection cascade prefers mesh-bound
armatures and skin-weight evidence — see
[[Skeleton Classification Rules]]). It maps source bones onto the 28
`CORE_TARGETS`, resolves the Root for spec compliance, and emits two reports.
For a **crowd asset** (one armature packing many characters) it decomposes the
primary armature into per-character plans under a `characters` array.

**Stage 3 — ASAM Human Builder** (`asam_human_builder/`). Consumes
`build_plan.json` (cross-checking `classifier_report.json`), constructs a
`Grp_Root` empty containing an `Armature_<asset>` with the 28 core targets in
the ASAM hierarchy. The builder deterministically synthesizes missing extremities (e.g. eyes, fingers) and splits single spines to guarantee **100% 28-target compliance**. It then duplicates the driven meshes, rebinds them to the generated armature, and renames vertex groups, securely **consolidating orphaned skin weights** (such as from collapsed finger bones) onto the nearest mapped ASAM ancestor. Finally, it preserves anatomical extras and writes `builder_report.json`. For a crowd plan, it flawlessly decomposes the crowd (e.g., tested on a 66-character single-armature crowd with zero cross-character mixing), building one ASAM human per character.

> **Single-character invariant.** A normal single-character asset is built
> byte-for-byte the same whether or not the crowd path exists; crowd fan-out only
> triggers when ≥ 2 distinct characters are detected (by namespace prefix,
> hierarchy connectivity, or spatial clustering). This is guarded by
> a comprehensive suite of **390 automated regression tests**.

---

## 3. The three reports

The pipeline's stage boundaries are JSON files. Three reports flow through a
run; crowd assets add a `characters` array to the first two. All examples below
are **trimmed** — fields elided with `…` — to show shape, not every key.

### 3.1 `classifier_report.json` — mapping + why

The auditable record of what the classifier decided and on what evidence.

```jsonc
{
  "asset_summary": {
    "asset_name": "my_asset",
    "armature_count": 1,
    "discovered_armatures": ["rig"],
    "ranking": [ { "armature_name": "rig", "ranking_score": 12.3,
                   "mapped_core_targets": 28, "selection_tiebreaker": "mesh_bound_term", … } ]
  },
  "armatures": [ /* full per-armature report for every candidate */ ],
  "recommended_primary_armature": "rig",
  "semantic_mapping": {
    "Hand_Left": {
      "source_bone": "DEF-hand.L",
      "confidence": 0.91,
      "action": "direct_map",
      "decision": "structure_confirmed_by_name",
      "evidence": { "name": 0.95, "hierarchy": 1.0, "geometry": 0.8,
                    "structural": 0.6, "source_origin": "primary", "role": "deform" },
      "notes": []
    }
    /* … one entry per core target … */
  },
  "root_resolutions": [ { "mode": "reuse_existing_root", … } ],
  "placement_metadata": { … },
  "mesh_binding": { … },
  "missing_targets": [],
  "ambiguous_targets": [],
  "unclassified_bones": [],
  "review_flags": [],
  "deferred_targets": []
}
```

- `semantic_mapping` maps each of the 28 `CORE_TARGETS` to its chosen source
  bone, a `confidence`, a builder `action`, a reconciliation `decision`, the
  four evidence channels, and human-readable `notes`. (Action and decision tags
  are documented in [[Skeleton Classification Rules]].)
- `missing_targets` / `ambiguous_targets` / `unclassified_bones` / `review_flags`
  surface gaps and low-confidence decisions for review.
- **Crowd:** `semantic_mapping` is replaced by a top-level `characters` array
  (one mapping per character), and `asset_summary` gains
  `character_decomposition`.

### 3.2 `build_plan.json` — the build recipe

The minimal, imperative instruction set for the builder. Derived from
`classifier_report.json` but stripped to actions and geometry.

```jsonc
{
  "asset_name": "my_asset",
  "recommended_primary_armature": "rig",
  "actions": {
    "rename": [ { "source": "DEF-hand.L", "target": "Hand_Left" }, … ],
    "create": [ { "target": "Eye_Left", "parent": "Head" }, … ]
  },
  "root_resolutions": [ { "mode": "create_new_root", "subtree_name": "Grp_Root", … } ],
  "placement_metadata": { … },
  "mesh_binding": { … },
  "proposed_asam_hierarchy": {
    "object_nodes": [ { "name": "Grp_Root", "parent": null },
                      { "name": "Armature_my_asset", "parent": "Grp_Root" } ],
    "bone_parents": { "Hip": "Root", "Lower_Spine": "Hip", … }
  },
  "extras_preserved": [ … ]
}
```

- `actions.rename` maps existing source bones onto core-target names
  (`direct_map` / `alias_map`); `actions.create` lists targets the builder must
  synthesize (`create_in_builder`), each with its ASAM parent.
- `proposed_asam_hierarchy` is the target object/bone tree (`Grp_Root` →
  `Armature_<asset>` → bones parented per `TARGET_PARENTS`).
- `extras_preserved` records non-core anatomical bones to carry across.
- **Crowd:** adds a `characters` array of per-character plans.

### 3.3 `builder_report.json` — what was built

The builder's record of the executed run, for traceability.

```jsonc
{
  "asset_name": "my_asset",
  "source_armature_name": "rig",
  "generated_collection_name": "ASAM_my_asset",
  "group_root_name": "Grp_Root",
  "generated_armature_name": "Armature_my_asset",
  "root_mode": "create_new_root",
  "built_core_targets": [ "Root", "Hip", … ],
  "targets_from_source_geometry": [ "Hand_Left", … ],
  "targets_created_heuristically": [ "Eye_Left", … ],
  "duplicated_meshes": [ … ],
  "preserved_extras_count": 4,
  "warnings": []
}
```

- `built_core_targets` should list all 28 on a clean build;
  `targets_from_source_geometry` vs `targets_created_heuristically` distinguishes
  bones lifted from the source rig from bones the builder had to synthesize.
- **Crowd:** the report carries a `characters` array (one sub-report each) plus
  `failed_characters`.

---

## 4. Canonical extraction schema (#6)

The inspector's JSON is the contract between Blender and the rest of the
pipeline. Each armature produces two files with the **same** top-level shape;
they differ only in which bones are included (`_all` = every bone; `_filtered` =
`DEF-*` only, when present).

```jsonc
{
  "armature_name": "rig",
  "source_file": "/path/to/asset.blend",
  "filter": "DEF-",                 // or null for the _all file / no-DEF rigs
  "bone_count": 65,
  "hierarchy": { "DEF-spine": ["DEF-spine.001"], … },   // bone -> child names
  "bones": [ /* per-bone records, see below */ ],
  "chains": {
    "spine": [ ["DEF-spine", "DEF-spine.001", …] ],
    "leg":   { "left": [ … ], "right": [ … ], "unsided": [ … ] },
    "arm":   { "left": [ … ], "right": [ … ], "unsided": [ … ] }
  },
  "placement_metadata": { … },
  "mesh_binding": { … }
}
```

### 4.1 Per-bone record

The durable per-bone payload (`extract_bone_geometry`). All coordinates are in
**armature-local space** (`head_local` / `tail_local`):

```jsonc
{
  "name": "DEF-upper_arm.L",
  "parent": "DEF-shoulder.L",       // or null at a root
  "head": [x, y, z],                // joint start, local space
  "tail": [x, y, z],                // joint end, local space
  "length": 0.281,
  "matrix_local": [ [..4..], [..4..], [..4..], [..4..] ]   // 4x4 rest transform
}
```

These five geometric fields — `parent`, `head`, `tail`, `length`,
`matrix_local` — are name-free: they describe the skeleton's structure and
geometry independent of any naming convention, which is exactly what the
classifier's structural inference relies on (see [[Skeleton Classification
Rules]]).

### 4.2 `chains`

Heuristic kinematic chains detected from names + hierarchy (spine, and
left/right/unsided legs and arms). These are hints; the classifier re-derives
and cross-checks chains structurally.

### 4.3 `placement_metadata`

Self-contained spatial framing for the rig, so later stages need no Blender
access to reason about up/forward/side:

```jsonc
{
  "bounds_source": "meshes",        // or "bones_fallback"
  "driven_meshes": ["Body"],
  "bbox_min": [x, y, z],
  "bbox_max": [x, y, z],
  "bbox_height": 1.78,
  "bbox_ground_center": [x, y, z],  // ground-projected centre; Grp_Root origin
  "forward_axis": { "index": 1, "name": "y", "sign": -1 },
  "side_axis":    { "index": 0, "name": "x", "sign": 1 },
  "up_axis":      { "index": 2, "name": "z", "sign": 1 }
}
```

Bounds prefer the driven mesh's bounding box (`bounds_source: "meshes"`); when no
mesh drives the armature they fall back to bone head/tail points
(`bones_fallback`). The semantic axes are **inferred from geometry**, not
assumed: the up axis is the longest-span axis, the side axis is the one best
separating left/right-named bones, and signs are oriented from head/foot and
left/right groupings.

### 4.4 `mesh_binding`

How meshes attach to this armature — the basis for the "build from what the mesh
is weighted to" rule. Per driven mesh it records the `armature_link` (`parent`,
`modifier`, or `parent_and_modifier`), the modifier stack, vertex-group names,
**per-group weighted-vertex counts**, and material slots. Weighted-vertex counts
are what let the classifier rank armatures by real skin influence and assign
crowd meshes to the right character.

---

## 5. Blender armature data-model reference (#5)

Background for reading the inspector. Open Jaywalker treats the **bone hierarchy
and geometry as the reliable signal** and orientation/naming as unreliable (see
the [[Research Log]] entries on hierarchy stability and FBX orientation
mismatch).

- **Object vs datablock.** An armature exists as a `bpy.types.Object`
  (`type == 'ARMATURE'`, with a world transform) wrapping an Armature **datablock**
  (`bpy.data.armatures`) that owns the bones. An armature datablock can have zero
  object users; the inspector dumps both so "missing armature" cases are
  diagnosable.
- **Bone geometry.** Each rest-pose bone exposes `head_local` / `tail_local`
  (endpoints in armature space), `length`, and `matrix_local` (the 4×4 rest
  transform). The inspector exports exactly these so geometry is preserved
  independent of the file's coordinate conventions.
- **Role prefixes.** Rigify-generated rigs prefix bones by role: `DEF-`
  (deformation), `ORG-` (original/auxiliary), `MCH-` (mechanism), plus control
  bones. Only `DEF-` bones drive the mesh, so the `_filtered.json` view isolates
  them — but the prefixes are Rigify-only and never assumed elsewhere.
- **Empty/node hierarchies.** Some assets (including ASAM OpenMATERIAL exports)
  encode their skeleton as a tree of Empties rather than an Armature object. When
  no armature object is present the inspector prints the object parent–child
  tree instead, so these are still inspectable.
- **Mesh binding.** A mesh is "driven" by an armature when it is parented to it
  **or** carries an Armature modifier targeting it. Vertex groups (named per
  bone) carry the skin weights; their weighted-vertex counts are the strongest
  evidence of which bones actually deform the body.

---

## 6. Add-on, build & install workflow

The pipeline ships as an installable Blender add-on, **"Open Jaywalker"**, with a
headless script path retained for automation.

### 6.1 Interactive: the N-panel

Once installed, the add-on adds an **Open Jaywalker** tab to the 3D Viewport
sidebar (`View3D > Sidebar > Open Jaywalker`). The workflow is three clicks:

1. **Run pipeline** (`open_jaywalker.run_pipeline`) — runs the inspector on the
   open scene, then the classifier, and prepares the build plan.
2. **Plan summary** — the panel shows the recommended primary armature, the
   mapped/total core-target count, crowd character count (if any), and any
   missing targets.
3. **Build** (`open_jaywalker.build`) — builds the ASAM human(s) from the
   prepared plan and reports a one-line success banner.

The panel's `Build` button only enables once a plan exists; the add-on purges
previously generated artifacts before each run so re-runs are clean. Following a successful build, the panel also exposes **source/generated visibility toggles**, **per-character `.blend` and `.glb` batch export** options for crowds, and a seamless **glTF to OSGB** export path to ensure OpenSCENARIO simulator interoperability.

### 6.2 Building the installable zip

`src/` is the source of truth. The add-on zip is assembled by a build script
that copies the four pipeline packages (`armature_inspector`,
`phase3_classifier`, `asam_human_builder`, `pipeline`) plus `pipeline_paths.py`
and the `addon/` UI sources into a single `open_jaywalker/` package and zips it:

```bash
python tools/build_addon.py
# -> dist/open_jaywalker-<version>.zip   (version read from addon/__init__.py bl_info)
```

**Install** the produced zip via Blender → *Edit ▸ Preferences ▸ Add-ons ▸
Install…* and select `dist/open_jaywalker-<version>.zip`, then enable
**Open Jaywalker**.

> **Install the built zip, not the repo `addon/` folder.** The `addon/` sources
> alone do not contain the pipeline packages — those are bundled in only by the
> build step. Pointing Blender at the repo `addon/` directory yields a
> non-functional add-on.

### 6.3 Headless / automation entry point

For batch and CI runs, `src/pipeline/main.py` runs the whole pipeline in one
Blender launch (inspect → classify → gate → build). After the plan is written, a
build gate decides whether to continue:

- a live `[y/N]` prompt when stdin is a TTY;
- otherwise the `OPEN_JAYWALKER_AUTO_BUILD` env toggle, or `--build` / `--no-build`
  passed after Blender's `--` separator;
- default: stop after writing the plan and print how to build.

```bash
blender my_asset.blend --background --python src/pipeline/main.py -- --build
```

The standalone builder entry `src/asam_human_builder/main.py` can also be run
against an already-written plan (`-- --asset-dir output/<asset>`), and the
classifier alone runs in any Python env:
`python src/phase3_classifier/main.py --asset-dir output/<asset>`.

---

## See also

- [[Skeleton Classification Rules]] — the 28 core targets, name-free structural
  inference, decision tags, and crowd decomposition.
- [[Standards and Compliance]] — the ASAM OpenMATERIAL target hierarchy.
- [[Research Log]] — the experiments behind the hierarchy-first, name-free design.
- [[Glossary and Conventions]] — terminology.

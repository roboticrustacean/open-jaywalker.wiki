## Problem

The pipeline creates a separate ASAM armature and preserves the source rig, but the exportable result is not yet a **deformable, skinning-consistent** character in the OpenMATERIAL sense: meshes stay bound to the **source** skeleton, and vertex groups still use **source** bone names. Simulation scope sits elsewhere; this project should still produce an off-the-shelf style asset that is structurally and skinning-wise usable as an **OpenMATERIAL-oriented** output.

## Goals

One agreed **architecture** for: 
1. what the **inspector** exports as **mesh–binding evidence**
2. how the **builder** assembles `GeneratedCharacter` (generated armature, duplicated meshes, remapped vertex groups, reports)
3. what **“done”** means for **compliance** vs **Blender-only** validation.
**Non-goals:** Gait, DOF limits, and scenario or simulation behavior are out of scope for this design.


## Architecture overview

```mermaid
flowchart LR
  subgraph evidence [Inspector evidence]
    A[armature + scene objects] --> B[export_armature_json + mesh_binding]
  end
  subgraph machine [Downstream]
    B --> C[Classifier / build_plan]
    C --> D[Builder: collection + duplicate + retarget + remap]
    D --> E[Reports and optional validation]
  end
```

**Evidence layer:** Extend inspector output with machine-readable **per-mesh** binding: how each mesh is driven by the **exported** armature, vertex group names, optional weight summaries, and material slot identifiers. **Binding data lives at the top level** of the same `{armature}_all.json` and `{armature}_filtered.json` objects (sibling to `placement_metadata`, not nested inside it), so downstream tools can grep and version a stable contract without walking nested placement data.

**Build layer (future issues):** For the classifier’s **recommended** source armature, **duplicate** only meshes that are **driven** by that armature; place copies under the **generated** collection; **retarget** the Armature modifier to the new `Armature_*` object. Source meshes and source armature remain unchanged.

**Remap layer (future issues):** For each ASAM **deform** bone, use **build_plan** / classifier mapping `source_bone` → **target** name: copy or merge weights from source vertex group(s) into ASAM-named groups on the **duplicate**; log unmapped or ambiguous groups. Blender deforms by **vertex group name** matching **bone** names; renaming groups to ASAM names is required for correct deformation on the new rig.

## Inspector: placement of binding data in JSON

Each per-armature export (e.g. `Armature_all.json`, `Armature_filtered.json`) is already scoped to a single **armature object**. Add a **top-level** key:

| Key            | Description |
|----------------|-------------|
| `mesh_binding` | Evidence for how meshes in the file’s scene are bound to **this** armature: driven meshes, link type, modifiers, vertex groups, optional stats, material slots. |

**Preserve** existing `placement_metadata` and `placement_metadata.driven_meshes` (sorted name list for bounds / backward compatibility). **Extend** the story: `driven_meshes` remains the high-signal list of mesh object names; `mesh_binding` holds **structured** detail for the same and additional eligibility rules as implemented in #18.

If a future tool merges multiple armatures into one JSON, it must namespace by armature; today’s on-disk files remain **one armature per file**, so `mesh_binding` does not need a second armature key beyond what `armature_name` already provides at the top of the file.

## Inspector: `mesh_binding` shape (contract)

The following is the **intended** contract for implementers. Exact field names in nested objects should match implementation in #18; tests will lock **presence**, **deterministic ordering** (e.g. meshes by name, groups by name, modifier stack top-to-bottom), and **stable** summaries.

- **Root object** `mesh_binding` includes at minimum:
  - `armature_object_name`: string, same object as the export (echo / forward-compat).
  - `meshes`: array of per-mesh records, **sorted by mesh object name** (determinism for tests and diffs).

- **Per-mesh record** (for each mesh that is **driven** by this armature under the same rules as today’s bounds: **parent** chain to this armature **or** an **ARMATURE** modifier with `object` = this armature; multi-mesh characters supported):
  - `mesh_name`: object name.
  - `armature_link`: one of `parent` | `modifier` | `parent_and_modifier` (or equivalent enum documented in #18) describing how the mesh is associated with the armature.
  - `modifiers`: ordered list of relevant modifiers (at least `ARMATURE` entries): type, `name`, `object` (target armature name if any), and **stack order** where relevant to deformation order.
  - `vertex_groups`: sorted list of **vertex group names** on the mesh.
  - `vertex_group_stats` (optional but recommended for advisor-facing reports): per-group or aggregate summaries, e.g. count of **non-empty** groups, optional **weighted vertex counts** per group where feasible without heavy cost.
  - `material_slots`: identifiers for each slot (e.g. index + material name if assigned), **deterministically ordered** (e.g. by slot index).

- **Driven set:** The set of mesh names that appear in `mesh_binding.meshes` must be **consistent** with the rule used for `placement_metadata.driven_meshes` and bbox collection (same “driven by this armature” definition). Any mesh listed in `driven_meshes` should have a corresponding entry in `mesh_binding.meshes` when binding data is successfully collected; if a mesh is listed with partial failure, the report should say so in a structured way (e.g. `warnings` on the record or a sibling list) rather than silent omission—exact field for **warnings** to be defined in #18 with tests.

## Classifier and builder: consumption (contract direction)

- The **classifier** already selects a **recommended** source armature and produces **build_plan** with **source_bone** → **ASAM** target names for **core** mapping. The builder uses that mapping for **remap** and reports.
- **No change** to classifier/builder **behavior** in the **first** implementation issue beyond **reading** the new `mesh_binding` fields when useful for logging or validation (optional, #18). **Mesh duplication and retarget** (#19) and **weight remap** (#20) **depend** on the driven-mesh rule and optional evidence fields matching this spec.

## What “done” means

**OpenMATERIAL-oriented** success is **not** met by hierarchy alone; it requires the **generated** rig to **deform** the **duplicated** mesh with **ASAM** group names, as validated in #21.


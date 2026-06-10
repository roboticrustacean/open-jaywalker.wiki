# Glossary and Conventions

This glossary defines the core terminology, concepts, and conventions used
throughout the **Open Jaywalker** project. It is intended to keep documentation,
implementation, and research consistent.

> **Scope note.** Open Jaywalker's responsibility ends at producing correct,
> self-consistent ASAM OpenMATERIAL-compliant humans (rig **and** skinned mesh).
> Behaviour, gait, locomotion, pedestrian–vehicle interaction, and scenario
> authoring are **out of scope** — they belong to the downstream OpenX tooling
> (OSI / OpenSCENARIO) that consumes these assets. Terms for that downstream
> domain are intentionally **not** defined here.

When conflicts arise, **ASAM documentation takes precedence**, then the project
tests, then this glossary (see the source-of-truth hierarchy in the project
notes).

---

# 1. Core Concepts

### Automated Pipeline
A deterministic sequence of stages that converts an arbitrary humanoid asset into
a standardized, ASAM-compliant human without manual intervention.

### Rule-Based / Deterministic System
A system that applies fixed logic to classify, map, and transform data. Given the
same input, Open Jaywalker produces the same reports and the same built asset
every time.

### Asset
A 3D model (typically a pedestrian/human) including meshes, materials, armatures,
and animations. May be single-character or a **crowd**.

### ASAM-Compliant Human
An asset whose rig and skinned mesh satisfy the ASAM OpenMATERIAL Human object
structure — the 28 core skeleton bones in the spec hierarchy under
`Grp_Root → Armature_<Name>`, with the mesh deforming correctly on that rig.

### Self-Consistent
Every bone of a generated human comes from the **same** source body — no
"Frankenstein" mixing of parts across characters.

---

# 2. Skeleton & Rigging Terminology

### Armature
A hierarchical structure of bones used to control deformation and animation of a
mesh. Exists as a Blender Object wrapping an Armature datablock.

### Bone
A transform node in an armature representing a joint or segment of a skeleton.
Each bone has a head, tail, length, and a local rest matrix.

### Bone Hierarchy
The parent–child relationships between bones. Open Jaywalker treats hierarchy and
geometry — **not** names or visual orientation — as the reliable signal.

### Head / Tail
The start and end points of a bone in armature-local space (`head_local` /
`tail_local`). Heads are stable across coordinate conventions; tail direction is
not (see [[Research Log]] on FBX orientation).

### Root Bone
The top-most bone of a source skeleton. In ASAM output, the compliant `Root` bone
sits directly under `Armature_<Name>` and parents only the `Hip`.

### Kinematic Chain
A sequence of connected bones forming a limb or the spine (e.g. arm, leg, spine).

### Deformation Bones (`DEF-` bones)
Bones that directly drive mesh deformation. In Rigify rigs they carry a `DEF-`
prefix; the inspector's filtered view isolates them. The prefix is Rigify-only
and never assumed elsewhere — the durable signal is the **skin weights**.

### Organizational / Mechanism / Control Bones (`ORG-` / `MCH-` / control)
Helper bones used for rig construction, internal mechanism, or animation control.
They do not deform the mesh and are down-weighted during classification.

### Vertex Group
A named group of mesh vertices with weights. Blender deforms a mesh by matching
**vertex group names to bone names**, so the builder renames groups to ASAM names
on the duplicated mesh.

---

# 3. ASAM & OpenX Standards

### ASAM OpenMATERIAL 3D
The standard defining the structure, naming, and semantics of 3D assets for
simulation. Section 7.3.3 defines the Human object hierarchy Open Jaywalker
targets.

### Human Object (ASAM)
The predefined structure describing a pedestrian asset: object containers
(`Grp_Root`, `Body_<Name>`, …) plus the core skeleton.

### 28 Core Targets
The 28 ASAM core-skeleton bones the builder must produce (`CORE_TARGETS` in
`classifier.py`): Root, Hip, Lower/Upper Spine, Neck, Head, both Eyes, and the
left/right arm, leg, hand, and foot chains including fingers, thumbs, and toes.
See [[Skeleton Classification Rules]].

### Node Hierarchy
The required parent–child structure of nodes (Root → Hip → Spine → limbs) defined
by the standard and encoded in `TARGET_PARENTS`.

### Naming Convention (ASAM)
PascalCase-with-underscores node names, no spaces or special characters, with
`_Left` / `_Right` side suffixes (e.g. `Upper_Arm_Left`, `Lower_Leg_Right`).

### OpenX Ecosystem
The family of ASAM standards for simulation interoperability — **downstream** of
Open Jaywalker.

### OpenSCENARIO / OSI
OpenSCENARIO defines simulation scenarios and behaviour events; OSI (Open
Simulation Interface) defines communication between simulation components. Both
consume Open Jaywalker output; neither is implemented here. See
[[Standards and Compliance]].

### esmini
An OpenSCENARIO-compatible simulator built on OpenSceneGraph, used to validate the interoperability and loadability of the pipeline's generated assets.

### glTF
The standard 3D transmission format used as the initial export artifact from the pipeline.

### .osgb
The OpenSceneGraph binary format. Since stock OpenSceneGraph cannot read glTF directly, the pipeline includes a deterministic conversion step (`glb_to_osgb`) to bridge the ASAM ecosystem to OpenX simulators.

---

# 4. Pipeline Components

### Armature Inspector (Phase 2)
A Blender Python tool (`src/armature_inspector/`) that extracts per-bone geometry,
hierarchy, kinematic chains, placement metadata, and mesh binding into JSON.

### Classifier (Phase 3)
A pure-Python, deterministic system (`src/phase3_classifier/`) that maps source
bones onto the 28 core targets and writes `classifier_report.json` +
`build_plan.json`.

### ASAM Human Builder
A Blender Python tool (`src/asam_human_builder/`) that constructs the compliant
rig, duplicates and rebinds the skinned mesh, and writes `builder_report.json`.

### Structural Skeleton (name-free inference)
The module (`structural_skeleton.py`) that reconstructs root / spine / limb chains
and per-bone roles from topology and geometry **alone** — no name keywords —
providing the `structural` evidence channel.

### Evidence Channels
The four independent signals scored per (target, bone) pair: **name**,
**hierarchy**, **geometry**, and **structural**. Combined into a confidence whose
channel weights depend on the rig's name quality.

### Selection Cascade
The ordered tiebreaker that picks the **primary armature** to build from,
prioritizing mesh binding and skin-weight evidence over names.

### Binding Decisive Primary Armature
The specific armature selected by the classifier because it possesses the strongest skin-weight evidence (it actually deforms the meshes). This ensures the pipeline builds from the true skeleton rather than a non-deforming control rig.

### Mesh Binding
The recorded relationship between meshes and an armature (parent / armature
modifier / both), with vertex-group names and weighted-vertex counts — the basis
for the "build from what the mesh is weighted to" rule.

---

# 5. Reports & Artifacts

### The Three Reports
- **`classifier_report.json`** — the mapping and the evidence behind it (the
  "why").
- **`build_plan.json`** — the imperative build recipe (renames + creates).
- **`builder_report.json`** — what was actually built.

Crowd assets add a top-level `characters` array to the first two. See
[[Architecture]] §3.

### Grp_Root
The empty object at the root of each generated ASAM human's collection; parents
the generated `Armature_<Name>`.

### ASAM Geometry Containers
The standardized structure enclosing the asset. Specifically, the generated container holds the `Grp_Root`, the generated `Armature_<Name>`, and the duplicated, rebound meshes (like `Body_<Name>`) as siblings.

### Build Plan Actions
`actions.rename` (existing bones renamed to core targets) and `actions.create`
(targets the builder must synthesize), each with its ASAM parent.

### Decision Tags
Two orthogonal labels per resolved target: a builder **action**
(`direct_map`, `alias_map`, `repair_in_builder`, `create_in_builder`, `review`)
and a reconciliation **decision** (`structure_confirmed_by_name`, `name_override`,
`structure_only`, `conflict_review`).

---

# 6. Crowd Terminology

### Crowd Asset
One armature packing many characters (e.g. `1000idles.blend`: 66 characters /
1717 bones under a shared `_rootJoint`).

### Character Prefix
The per-character bone-name namespace (e.g. `Female000`) used to segment a crowd;
stripped to reveal the role token (`Pelvis`, `Spine0`, `COM`).

### Crowd Decomposition
Splitting one multi-character armature into per-character plans, each classified
independently from its own bones, under a `characters` array.

---

# 7. Blender & Technical Terms

### bpy
Blender's Python API. Only the inspector and builder stages use it; the
classifier is pure Python.

### Object vs Datablock
An armature exists as a `bpy.types.Object` (with a world transform) wrapping an
Armature datablock (`bpy.data.armatures`) that owns the bones.

### `matrix_local`
A bone's 4×4 rest transform in armature space, exported by the inspector so
geometry survives independent of coordinate conventions.

### Placement Metadata
Self-contained spatial framing for a rig (bounding box, ground-center, and
geometry-inferred up/side/forward axes) so downstream stages need no Blender
access.

### Empty/Node Hierarchy
Some assets (including ASAM exports) encode a skeleton as a tree of Empties rather
than an Armature; the inspector prints the object tree in that case.

### Add-on (N-panel)
The installable **Open Jaywalker** Blender add-on; adds a sidebar panel with
**Run pipeline → plan summary → Build**. See [[Architecture]] §6.

### Headless Entry
`src/pipeline/main.py` runs the whole pipeline in one Blender launch for
automation, gated by `OPEN_JAYWALKER_AUTO_BUILD` / `--build`.

---

# 8. Conventions

### ASAM Naming Rules
- PascalCase with underscores; no spaces or special characters.
- `_Left` / `_Right` side suffixes.
- Armature: `Armature_<CharacterName>`; geometry containers: `Body_<Name>`,
  `Clothing_<Name>`, `Hair_<Name>`, `Accessories_<Name>`.

### Coordinate System (ASAM target)
- **X**: forward, **Y**: lateral/side, **Z**: up (right-handed). Reference pose is
  the A-pose. Open Jaywalker **infers** a source rig's axes from geometry rather
  than assuming this layout.

### Bone Orientation (ASAM target)
- Local Y aligns with the bone's longitudinal direction (parent → child); local X
  points forward. (Exceptions for eye, foot, and toe bones.)

### File Organization
- Inspector/classifier outputs live under `output/<asset>/` (override with
  `OPEN_JAYWALKER_OUTPUT_ROOT`). Intermediate JSON is kept for auditability and
  debugging.

---

# 9. Development Phases

The shipped pipeline corresponds to the first phases of the
[[Project Plan]]:

- **Phase 1 – Research & Standards Review** — extract ASAM requirements.
- **Phase 2 – Automated Asset Analysis** — the armature inspector.
- **Phase 3 – Rule-Based Classification & ASAM Builder** — classifier + builder.
- **Phase 4 – Automation & Repeatability** — the installable add-on and headless
  entry point.

Behaviour/normalization/interaction phases are **out of scope** (downstream
OpenX).

---

## Notes

- This glossary is **iterative** — update it as terminology evolves.
- Definitions prioritize **project relevance over generality**.
- See also: [[Architecture]], [[Skeleton Classification Rules]],
  [[Standards and Compliance]].

# Skeleton Classification Rules

This page documents how the Phase 3 classifier (`src/phase3_classifier/`) maps
the bones of an arbitrary humanoid rig onto the ASAM core skeleton: the target
set and hierarchy, the four evidence channels it scores, the name-free
structural skeleton graph, how naming conventions are handled, the decision and
reconciliation tags it emits, and how it decomposes crowd assets into
per-character plans.

The classifier is **pure Python and deterministic** — same input JSON, same
report, every time. It reads the inspector's extraction schema (see
[[Architecture]] §4) and writes `classifier_report.json` + `build_plan.json`.
Where this page and the code disagree, the code and tests win.

---

## 1. Guiding principle: build from weights, not names

The durable rule of the project is: **build from whatever the mesh is weighted
to — never assume a naming convention.** Bone names vary wildly across rigs and
are often junk; bone *hierarchy* and *geometry* are stable across conventions
(see the [[Research Log]]). So the classifier never trusts names alone. It scores
several independent kinds of evidence and lets the name-free signals override a
misleading name when they disagree.

---

## 2. The 28 core targets (`CORE_TARGETS`) and hierarchy

The builder must produce exactly these 28 ASAM core-skeleton bones. They form a
single tree rooted at `Root` (which itself parents under the generated
`Armature_<asset>`). The parent of each target is fixed in `TARGET_PARENTS`:

```mermaid
flowchart TD
    Root --> Hip
    Hip --> Lower_Spine --> Upper_Spine --> Neck --> Head
    Head --> Eye_Left
    Head --> Eye_Right
    Upper_Spine --> Shoulder_Left --> Upper_Arm_Left --> Lower_Arm_Left --> Hand_Left
    Hand_Left --> Full_Thumb_Left
    Hand_Left --> Full_Fingers_Left
    Upper_Spine --> Shoulder_Right --> Upper_Arm_Right --> Lower_Arm_Right --> Hand_Right
    Hand_Right --> Full_Thumb_Right
    Hand_Right --> Full_Fingers_Right
    Hip --> Upper_Leg_Left --> Lower_Leg_Left --> Foot_Left --> Full_Toes_Left
    Hip --> Upper_Leg_Right --> Lower_Leg_Right --> Foot_Right --> Full_Toes_Right
```

| Region | Targets |
| :--- | :--- |
| Spine column | `Root`, `Hip`, `Lower_Spine`, `Upper_Spine`, `Neck`, `Head` |
| Head | `Eye_Left`, `Eye_Right` |
| Left arm | `Shoulder_Left`, `Upper_Arm_Left`, `Lower_Arm_Left`, `Hand_Left`, `Full_Thumb_Left`, `Full_Fingers_Left` |
| Right arm | `Shoulder_Right`, `Upper_Arm_Right`, `Lower_Arm_Right`, `Hand_Right`, `Full_Thumb_Right`, `Full_Fingers_Right` |
| Left leg | `Upper_Leg_Left`, `Lower_Leg_Left`, `Foot_Left`, `Full_Toes_Left` |
| Right leg | `Upper_Leg_Right`, `Lower_Leg_Right`, `Foot_Right`, `Full_Toes_Right` |

This is full ASAM §7.3.3 coverage — there are no deferred targets (`DEFERRED_TARGETS` is empty). The ASAM OpenMATERIAL standard explicitly defines a **"mitten-style" hand hierarchy** (`Full_Fingers`, `Full_Thumb`), rather than articulating individual digits. Currently, when mapping a fully articulated source hand, the builder **naively synthesizes** these mitten targets from scratch, leaving the real fingers as unmapped extra bones. Future work plans an **intelligent finger collapse** path that correctly uses the real middle finger's position and length to place the `Full_Fingers` target.

The order in `CORE_TARGETS` also defines `TARGET_PRIORITY`, used to break ties when two targets contend for one bone.

---

## 3. Evidence channels

For every (target, bone) pair the classifier computes up to four independent
evidence scores in `[0, 1]`:

| Channel | Question it answers | Source |
| :--- | :--- | :--- |
| **Name** | Does the bone's name suggest this target's family? | normalized name + convention aliases |
| **Hierarchy** | Is the bone in the right place in the parent–child tree / chains? | inspector `hierarchy` + chains |
| **Geometry** | Is the bone at the right height band / side / position? | head/tail, `placement_metadata` |
| **Structural** | Does the name-free skeleton labeler place this bone here? | structural skeleton (§4) |

These are combined into a `confidence` with **weights that depend on name
quality**. `compute_name_quality` measures how trustworthy the rig's names are
overall; when names are junk, weight shifts onto the structural and geometric
channels, so a rig with meaningless names is still classified from topology
alone. A bone with structural confirmation also gets a small `selection_score`
boost over a same-position bone whose only claim is a high-scoring name (e.g. a
Rigify control bone out-naming the real deform segment).

Each bone is also tagged with a **role** (`deform`, `auxiliary`, `mechanism`,
`control`) derived from prefixes/tokens; control and mechanism bones are
down-weighted so the mesh-driving deform bones win.

---

## 4. Name-free structural inference / skeleton graph (#7)

`structural_skeleton.py` reconstructs the body from **topology and geometry
alone — no name keywords** — and feeds the `structural` evidence channel. This
is what lets the classifier survive rigs with junk names, foreign conventions,
or tangled control overlays.

It first establishes a name-free spatial frame from `placement_metadata`: the
**up**, **side**, and **forward** axes and the **centerline**, all inferred from
the rig's geometry. Thresholds (how central is "central", how far a limb must
drop/spread) are expressed as fractions of the rig's span so they scale with rig
size.

The topological pass:

1. **`find_root`** — the body-spanning forest root (largest subtree).
2. **`extract_trunk`** — walk the central, ascending chain from the root,
   following the most-central child that doesn't descend; stop when a child goes
   clearly lateral (a limb) or symmetric branches appear (e.g. clavicles).
3. **`find_branch_points`** — locate the **hip** (symmetric pair branching
   primarily *downward* → legs) and the **shoulder girdle** (symmetric pair
   branching primarily *laterally* → arms) along the trunk.
4. **`segment_spine` / `segment_limb`** — split the trunk between hip and
   neck into lower/upper spine; split each limb chain into
   upper/lower/hand-or-foot (a 4-bone arm leads with a shoulder); the top
   central band becomes neck/head, with small symmetric head children as eyes.

Each labeled bone becomes a `StructuralLabel(family, side, confidence,
position)`.

**Geometric fallback.** Real generated rigs are often tangled — limbs parented
onto sibling control chains, parallel DEF/ORG/MCH overlays duplicating the
spine — so a single trunk walk can't pass through both branch points. When the
topological pass fails to recover a spine + both legs, `_reconstruct_geometric`
runs instead: it finds the longest connected near-centerline chain as the spine
column, gathers every off-centerline limb-tip chain (keeping *all* DEF/FK/IK
overlays so the structural channel votes for every co-located candidate),
classifies each as arm vs leg by drop-vs-spread, and pins the hip at the central
bone nearest the leg roots. The name channel then picks the canonical bone among
the co-located votes.

---

## 5. Per-convention handling

Convention is detected conservatively (`_detect_convention`) and only ever
*adds* alias evidence — it never overrides the structural/geometric signals.

- **Role prefixes (all rigs).** Leading `DEF-`/`ORG-`/`MCH-` map to roles
  (deform/auxiliary/mechanism); control tokens (`ctrl`, `ik`, `fk`, `pole`,
  `tweak`, `twist`, …) mark control bones. These are stripped during name
  normalization and used to down-weight non-deform bones.
- **Rigify.** Handled *through* the role prefixes plus name-free structural
  inference — there is **no Rigify alias table**. The `DEF-` deform bones already
  carry anatomical names, and structure disambiguates the rest.
- **Named alias conventions.** Two conventions carry an explicit alias map from
  compact name stems to scoring families (`BONE_CONVENTIONS`):
  - **`biped`** (3ds Max Biped): detected from `bip<n>` tokens, or a `com` +
    `pelvis` stem co-occurrence. Aliases e.g. `com→root`, `pelvis→hip`,
    `clavicle→shoulder`, `thigh→upper_leg`, `calf→lower_leg`, `toe→full_toes`.
  - **`mixamo`**: detected from the `mixamorig` namespace. Aliases e.g.
    `hips→hip`, `upleg→upper_leg`, `leg→lower_leg`, `toebase→full_toes`.

> **Spine is deliberately ambiguous by name.** A bone named only `Spine<n>`
> can't be split into lower vs upper by name, so the `spine` stem maps to *both*
> `lower_spine` and `upper_spine`. The spine-chain ordering (hierarchy/geometry)
> disambiguates which is which.

---

## 6. Resolution, decision tags & reconciliation

After scoring, `_resolve_targets` picks the best candidate per target, detects
**contested** bones (one bone winning several targets — the lower-priority
targets are flagged), and assigns each target two orthogonal tags.

### 6.1 Builder `action` (what the builder should do)

From `_decision_tag`, based on confidence and the separation from the runner-up
(interchangeable twins / adjacent same-chain segments are treated as ties so a
real mapping isn't demoted):

| `action` | Meaning |
| :--- | :--- |
| `direct_map` | High confidence, well-separated → rename source bone to the target. |
| `alias_map` | Good confidence → rename, recorded as an alias match. |
| `repair_in_builder` | Mapped, but geometry needs builder repair (e.g. a sided pelvis pair to be centered). |
| `split_in_builder` | Single bone mapped to two sequential targets → builder splits it geometrically (e.g. splitting a single spine bone into `Lower_Spine` and `Upper_Spine`). |
| `create_in_builder` | No real source bone → builder synthesizes it (e.g. missing eyes/toes). |
| `review` | Genuinely ambiguous/contested → flag for human review. |

`build_plan.json` turns these into `actions.rename` (direct/alias) and
`actions.create` (create_in_builder), each create carrying its ASAM parent.

### 6.2 Reconciliation `decision` (how name vs structure agreed)

From `_reconciliation_tag`, for auditability — *why* a mapping was trusted:

| `decision` | Name evidence | Structural evidence |
| :--- | :--- | :--- |
| `structure_confirmed_by_name` | present | present |
| `name_override` | present | absent |
| `structure_only` | absent | present |
| `conflict_review` | absent | absent |

### 6.3 Root compliance

The Root gets special treatment (`_resolve_root_compliance`) against ASAM
§7.3.3.1 / Grp_Root / Root references. The classifier checks the candidate root
is the sole source root, is vertical, its tail meets the Hip, and it parents only
the Hip. Depending on the result it emits `reuse_existing_root`,
`create_new_root` (synthesize a compliant vertical root at the ground-projected
centre), or `review`, with `blocker_codes`, `advisories`, and diagnostic offsets
recorded.

### 6.4 Hip → spine-root pivot reconciliation

Rigify-style rigs expose no central Hip — `pelvis.L/.R` are lateral deform
helpers and the lowest spine bone is the true pelvis pivot. When Hip resolves to
a lateral pelvis *pair* and a spine-chain root sits at the pelvis,
`_reconcile_hip_to_spine_pivot` moves Hip onto the spine root and shifts
`Lower_Spine` up one segment, preserving the displaced pelvis pair as Hip
children. Rigs with an explicit named Hip are untouched.

### 6.5 Review flags

`_build_review_flags` raises asset-level flags such as `multiple_roots`,
`root_noncompliant`, `missing_spine_chain`, `no_leg_chain`,
`control_bone_selected`, `side_conflict`, and `insufficient_head_evidence` — a
quick triage signal surfaced in the report and the add-on panel.

---

## 7. Selecting the primary armature

When an asset has several armatures, `classify_asset_folder` ranks them and
picks one to build from via an ordered **selection cascade** (each step breaks
ties from the previous):

1. `mesh_bound_term` — is the armature actually bound to a driven mesh (ARMATURE
   modifier link)?
2. `vertex_group_coverage` — how many of its bones appear as mesh vertex groups.
3. `deform_purity` — proportion of genuine deform bones.
4. `ranking_score` — the bundled scalar score.
5. `mapped_core_targets`, then `average_confidence`, then armature name.

Binding and skin-weight evidence lead deliberately: the armature that actually
deforms the body wins, not merely the one with the nicest names. The report
records which cascade step decided the pick in `selection_tiebreaker`.

---

## 8. Crowd decomposition

A **crowd asset** packs many characters into one armature (e.g. 66 characters /
1717 bones under a shared `_rootJoint`). `segmentation.py` decomposes the
selected primary armature into one plan per character.

Segmentation combines three complementary signals rather than relying on names
alone, so it degrades gracefully when a convention provides no usable namespace.

1. **Prefix detection** — when bone names carry a per-character prefix of
   letters + digits (e.g. `Female000`), `derive_character_prefix` extracts it and
   `strip_character_prefix` removes the namespace, prefix, and trailing `_<id>`
   to reveal the role token (`Female000Pelvis_093` → `Pelvis`). Bones group by
   prefix; a group needs at least `MIN_CHARACTER_BONES` (5).
2. **Graph connectivity** — bones with no usable prefix are segmented by
   hierarchy connected components (parent/child adjacency), so a character can be
   recovered from structure alone when names give nothing. Each component of at
   least `MIN_CHARACTER_BONES` becomes a character keyed by its root bone.
3. **Spatial clustering** — character groups whose bone centroids fall within a
   proximity threshold (and whose prefixes do not conflict) are merged. This
   reunites limbs that are disconnected in the bone hierarchy, as happens in
   constraint-driven deform rigs. Small leftover fragments (“strays”) are merged
   into the nearest character unless they bridge two characters, in which case
   they are treated as shared bones. Groups are still validated for connectivity
   and flagged `character_disconnected` when not a single connected subtree.
4. **Per-character views** — each group becomes a prefix-stripped `ArmatureInput`
   and is run through the *same* `classify_armature` path, so every character
   gets the full mapping, root resolution, and placement metadata, derived from
   its **own** bones (no cross-character mixing).
5. **Mesh assignment** — each mesh is assigned to the character that owns the
   majority of its weighted vertices; meshes that can't be attributed are listed
   as `unassigned_meshes`.

The result adds a `characters` array to both `classifier_report.json` and
`build_plan.json`, plus a `character_decomposition` block in `asset_summary`
(`source_armature`, `character_count`, `character_ids`, `shared_bones`,
`unassigned_meshes`).

> **Single-character guarantee.** Fan-out triggers only when ≥ 2 distinct
> character groups are accepted. A normal single rig — even one whose bones all
> share one prefix — yields exactly one group and flows through the unchanged
> flat report path, so single-character output is unaffected.

---

## See also

- [[Architecture]] — pipeline data flow, the three reports, the extraction
  schema, and the add-on/build workflow.
- [[Standards and Compliance]] — the ASAM OpenMATERIAL target hierarchy this maps
  onto.
- [[Research Log]] — why hierarchy and geometry are trusted over names.
- [[Glossary and Conventions]] — terminology.

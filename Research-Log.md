# Research Log: Human Object Hierarchy Analysis
**Date:** 2026-02-24  
**Source:** ASAM OpenMATERIAL 3D – Section 7.3.3

---

## Observations

### Structural Discrepancies
* **Visual Representation:** The provided diagrams collapse the digital structure of the hand into a single `Full_Hand_Left` entity.
* **Tabular Definitions:** The normative tables explicitly define separate entities for:
    * `Hand_Left`
    * `Full_Fingers_Left`
    * `Full_Thumb_Left`
* **Omissions:** No explicit "optional" or "conditional" qualifiers were found regarding limb subdivisions within the text of this section.

### Preliminary Interpretation
* **Normative vs. Illustrative:** Text-based tables within the standard are considered normative (mandatory), while diagrams are treated as simplified illustrative aids.
* **Strict Hierarchy:** In the absence of "optional" wording, the full hierarchy defined in the tables is assumed required for compliance.

---

## Open Questions

| Question | Context |
| :--- | :--- |
| **Mandatory Finger Subdivision?** | Is the subdivision of fingers strictly required for minimal compliance, or is the collapsed visual model an acceptable shortcut? |
| **Empty Clothing Instantiation?** | Should `Clothing_<Name>` containers be instantiated as empty objects, or omitted entirely if no clothing is present? |

---

## Summary of Initial Findings
> **Assumption:** The full object hierarchy must be implemented as defined in the tables. Subdivisions are not optional unless a specific "Condition" column or footnote explicitly states otherwise.

---

# Research Log: Rigify Metarig vs Generated Rig
**Date:** 2026-03-02  
**Source:** Blender Rigify Rig Testing

---

## Observations

### Dual Skeleton Structures in Rigify

When using the Rigify addon in Blender, two separate skeleton structures exist:

| Rig Type | Purpose |
| :--- | :--- |
| Metarig | Simplified anatomical template skeleton |
| Generated Rig | Full animation control rig |

The **metarig** contains a minimal set of bones representing the anatomical structure of a humanoid skeleton.

Typical characteristics observed in Rigify Metarigs:

- +27 bones (depending on metarig type, basic humanoid is the best for our purposes)
- clean hierarchy
- anatomical naming
- simple limb chains

The **generated rig**, created by Rigify’s generation process, expands the structure significantly and includes additional animation control infrastructure.

Typical characteristics:

- 200+ bones:
- control bones
- IK chains
- mechanism bones
- helper bones

---

### Structural Similarity to OpenMATERIAL Skeleton

Testing revealed that the Rigify metarig hierarchy is significantly closer to the skeleton hierarchy described in the OpenMATERIAL specification than the generated rig. If a Rigify metarig exists within a scene, we may prefer analyzing the metarig over the generated control rig. This may significantly simplify skeleton extraction by avoiding animation-specific bones. Currently for completeness' sake the inspector script extracts data from all of the bones in scene.

---

## Limitations

Asset store models rarely include the original metarig. In most cases only the generated animation rig is distributed with the asset.

---

## Summary of Findings

> **Observation:** Rigify metarigs closely resemble canonical humanoid skeleton hierarchies, while generated rigs introduce animation control complexity. When available, metarigs provide a cleaner basis for skeleton analysis.


# Research Log: Bone Hierarchy as Reliable Skeleton Signal
**Date:** 2026-03-13  
**Source:** Armature Inspector Experiments

---

## Observations

Experiments across multiple humanoid rigs revealed that **bone hierarchy relationships remain consistent even when other properties vary significantly**.

Across different models the following properties were observed to vary:

- bone orientation
- bone roll
- bone naming conventions
- bone display shapes

Despite these differences, the **parent–child hierarchy of major bones remains structurally similar**.

---

## Implications for Skeleton Analysis

Automated skeleton extraction algorithms should prioritize:

- parent-child relationships
- chain length
- hierarchy topology

rather than relying solely on visual orientation or naming conventions.

---

## Summary of Findings

> **Observation:** Bone hierarchy relationships provide a robust indicator of anatomical structure across different rigs and should serve as the primary signal for automated skeleton analysis.

# Research Log: FBX Bone Orientation Mismatch
**Date:** 2026-03-13  
**Source:** Third-Party Asset FBX Import Test

---

## Observations

Testing with a humanoid asset distributed as an FBX file revealed that **bone orientations may appear visually misaligned after import into Blender**.

The bones appeared rotated relative to the mesh despite the skeletal hierarchy being correct.

Observed characteristics:

- correct bone chains
- correct hierarchy
- visually rotated bone bodies

When entering Pose Mode and rotating bones, the mesh deformed correctly, indicating that the skeleton itself was functioning as expected.

---

### Likely Cause

Many FBX assets originate from external 3D software packages such as Maya or 3ds Max.

These applications use different bone axis conventions compared to Blender.

During import, Blender preserves the original orientation data, which may result in bones appearing visually rotated relative to the mesh.

---

## Implications for Skeleton Analysis

Visual bone orientation should **not be treated as a reliable indicator of anatomical direction**.

Instead, analysis should rely on bone hierarchy, and possibly head positions. Since orientation changes the bone tail direction but heads are still in the same place relatively.

These properties remain consistent across different coordinate systems and software conventions.

---

## Summary of Findings

> **Observation:** FBX imports may produce visually misaligned bones due to differing axis conventions between 3D software packages. This does not affect the validity of the skeleton hierarchy and should not influence automated skeleton analysis.

# Research Log: Name-Free Structural Inference
**Date:** 2026-04-20
**Source:** Phase 3 Classifier — structural skeleton experiments

---

## Observations

Building on the earlier finding that hierarchy is the most reliable signal,
experiments confirmed that a humanoid body can be reconstructed from **topology
and geometry alone, with no reliance on bone names**:

- The body-spanning root is the largest subtree.
- A central, ascending walk from the root recovers the spine "trunk".
- Symmetric branch pairs off the trunk identify the hip (branches descending →
  legs) and shoulder girdle (branches spreading laterally → arms).

Real generated rigs are frequently **tangled** — limbs parented onto sibling
control chains, and parallel DEF/ORG/MCH overlays duplicating the spine — so a
single topological trunk walk cannot always pass through both branch points.

---

## Implications for Skeleton Analysis

- A **geometric fallback** (longest near-centerline chain as spine; off-centerline
  limb-tip chains classified by drop-vs-spread) recovers the body when the
  topological pass fails.
- Spatial thresholds should be expressed as **fractions of the rig's span**, so
  they scale with rig size and stay unit-free.
- Name-free inference becomes a dedicated **evidence channel** whose weight rises
  as the rig's overall name quality falls — junk-named rigs classify from
  structure alone.

---

## Summary of Findings

> **Observation:** Anatomical structure can be inferred from topology + geometry
> without bone names. This name-free channel is what lets the classifier survive
> foreign conventions and junk-named rigs. Implemented in
> `src/phase3_classifier/structural_skeleton.py`; see
> [[Skeleton Classification Rules]] §4.

# Research Log: Skin Weights Over Names for Armature Selection
**Date:** 2026-05-04
**Source:** Multi-armature scene experiments

---

## Observations

When a scene contains several armatures (e.g. a Rigify `metarig` alongside the
generated `rig`, plus stray control armatures), the armature that should be built
from is the one **actually deforming the mesh** — not the one with the cleanest
names.

The strongest, most convention-independent signal is the **mesh binding**: which
armature a mesh is parented to or driven by via an Armature modifier, and how many
of its bones appear as **weighted vertex groups**.

---

## Implications for Skeleton Analysis

- Armature selection uses an ordered **cascade** that leads with mesh-binding and
  skin-weight evidence, falling back to mapped-target counts and confidence only
  to break ties.
- The durable project rule — **"build from whatever the mesh is weighted to, never
  assume a naming convention"** — is enforced here, not just in name scoring.

---

## Summary of Findings

> **Observation:** Skin weights and mesh binding are the most reliable signal for
> choosing which armature to build from. See [[Skeleton Classification Rules]] §7.

# Research Log: Crowd Decomposition
**Date:** 2026-05-18
**Source:** Multi-character ("crowd") asset experiments

---

## Observations

Some assets pack **many characters into one armature** (e.g. 66 characters /
1717 bones under a shared `_rootJoint`). Each character's bones share a
per-character name prefix (e.g. `Female000`), and each character forms a connected
subtree under the shared root.

---

## Implications for Skeleton Analysis

- A crowd can be segmented by deriving the per-character **prefix**, grouping
  bones, and validating each group as a single connected subtree.
- Each character is then classified through the **same** single-character path
  from its own bones — guaranteeing anatomical self-consistency (no mixing parts
  across characters).
- The single-character contract must be preserved: fan-out triggers only with
  ≥ 2 distinct prefixes, so normal single rigs are unaffected (guarded by
  regression tests).

---

## Summary of Findings

> **Observation:** One multi-character armature can be deterministically
> decomposed into per-character ASAM humans by name-prefix segmentation +
> connected-subtree validation, without sacrificing the single-character
> guarantee. See [[Skeleton Classification Rules]] §8.


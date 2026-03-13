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


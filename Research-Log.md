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
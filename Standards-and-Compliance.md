# Standards and Compliance

This page summarizes the standards Open Jaywalker targets, what "compliant" means
for the assets it produces, and how the surrounding OpenX standards
(OpenSCENARIO, OSI) relate to the project — without being implemented by it.

For the detailed normative requirements (node hierarchy, naming, coordinate
system), see
[[ASAM OpenMATERIAL 3D Human Object Requirements|ASAM-OpenMATERIAL-3D-Human-Object-Requirements]].
For how the pipeline meets them, see [[Architecture]] and
[[Skeleton Classification Rules]].

> **Tracking.** This page is maintained under
> [issue #2](https://github.com/roboticrustacean/open-jaywalker/issues).

---

## 1. The standard we comply with: ASAM OpenMATERIAL 3D

Open Jaywalker produces **ASAM OpenMATERIAL 3D Human objects**, as defined in the
specification's geometry section §7.3.3:

- **Spec:** <https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html>

A compliant human consists of:

- An object container tree: `Grp_Root → Armature_<Name>`, alongside geometry
  containers (`Body_<Name>`, and optionally `Clothing_<Name>`, `Hair_<Name>`,
  `Accessories_<Name>`).
- The **28 core skeleton bones** in the spec hierarchy (Root → Hip → spine →
  neck/head + eyes, and the left/right arm, leg, hand, and foot chains including
  fingers, thumbs, and toes).
- A skinned mesh that **deforms correctly** on that rig, with vertex groups named
  to match the ASAM bone names.

Open Jaywalker builds **all 28 core targets**. The ASAM OpenMATERIAL standard deliberately specifies a **"mitten-style" hand hierarchy** (`Full_Fingers`, `Full_Thumb`) rather than individual digits; the collapsed forms in the spec's illustrative diagrams are treated as simplifications (see the [[Research Log]] reasoning). Currently, targets with no usable source bone are **naively synthesized** by the builder so the output hierarchy is always complete. However, this is a recognized limitation: future work aims to implement an **intelligent finger collapse** path that maps fully articulated source hands onto the ASAM mitten targets using the real middle finger, rather than naively synthesizing inert targets.

---

## 2. What "compliant" means here

Compliance is checked at two levels:

1. **Structural compliance** — the generated object/bone hierarchy matches the
   ASAM spec: correct containers, all 28 core bones present, correct parent–child
   relationships, and ASAM-conformant names. Captured in `builder_report.json`
   (`built_core_targets`, `root_mode`, …) and asserted by the unit suite (see
   [[Test Cases & Results]]).
2. **Skinning / deformation compliance** — the duplicated mesh is bound to the
   generated `Armature_<Name>` and its vertex groups are renamed to ASAM bone
   names, so it deforms correctly. Hierarchy alone is **not** sufficient; this is
   validated by the in-Blender mesh-deformation runbooks.

The **Root** bone additionally has to satisfy ASAM origin rules (vertical, at the
ground-projected centre, parenting only the Hip); the classifier resolves this
explicitly and records blockers/advisories (see
[[Skeleton Classification Rules]] §6.3).

---

## 3. Source-of-truth hierarchy

When references disagree about the **target** structure, the ASAM OpenMATERIAL
human geometry spec wins. When references disagree about **current behaviour**,
the project's tests win, then design specs, then the wiki, then code comments.
This page and the requirements page describe intent; the tests describe the
shipped contract.

---

## OpenSCENARIO Context

[OpenSCENARIO](https://www.asam.net/standards/detail/openscenario/v200/) defines
**simulation scenarios and behaviour events** — how a pedestrian acts (walking,
stopping, crossing, yielding), trajectories, triggers, and interactions with
vehicles.

This is **downstream of and out of scope for** Open Jaywalker. The project's job
ends at producing a correct, self-consistent compliant human; **gait, locomotion,
DOF/motion limits, and pedestrian–vehicle interaction are the responsibility of
the OpenSCENARIO layer** that consumes these assets. Phase 1 research records the
interface assumptions at that boundary; the pipeline itself does not implement
them.

Note also that OpenSCENARIO does **not** define a 3D model container — a scenario
references an entity's model by name/property and leaves the file format to the
consuming simulator. For a worked example of taking the pipeline's canonical `.glb`
into [esmini](https://github.com/eclipse/esmini) (which renders via OpenSceneGraph
and ingests `.osgb`), see
[[Using Outputs in esmini / OpenSCENARIO|Using-Outputs-in-esmini-and-OpenSCENARIO]].

---

## Open Simulation Interface (OSI) Context

[OSI](https://www.asam.net/standards/detail/osi/) defines the **data interface
between simulation components** (e.g. environment/sensor models and the
simulator). It standardizes how objects — including pedestrians — are represented
and exchanged at runtime.

Like OpenSCENARIO, OSI sits **downstream** of Open Jaywalker. The compliant human
assets this pipeline emits are intended to be usable within OSI-based simulation
workflows, but the project does not produce OSI messages or runtime
representations itself.

---

## References

- **ASAM OpenMATERIAL 3D – Human object class and node hierarchy:**
  <https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html>
- **ASAM OpenMATERIAL:** <https://www.asam.net/standards/detail/openmaterial/>
- **OpenSCENARIO:** <https://www.asam.net/standards/detail/openscenario/v200/>
- **OSI:** <https://www.asam.net/standards/detail/osi/>
- [[ASAM OpenMATERIAL 3D Human Object Requirements|ASAM-OpenMATERIAL-3D-Human-Object-Requirements]] — detailed normative requirements.

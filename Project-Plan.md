# Project Scope and Core Approach

This project aims to develop a **Blender + Python–based automated pipeline** that analyzes and restructures human/pedestrian assets according to **ASAM OpenMATERIAL Human object principles** in a rule-based manner.

The pipeline will automatically classify skeleton structures, programmatically construct the ASAM OpenMATERIAL node hierarchy, and produce correct, self-consistent compliant humans (rig **and** skinned mesh). These assets are then ready for consumption by downstream OpenX simulation tooling.

The primary objective is to replace manual asset fixing with a **principle-based, repeatable, and scalable automation system**.

---

## Phase 1 – Research and Standards Review

In the first phase, the following standards and documentation will be studied in detail to extract minimum compliance requirements and structural principles:

- **ASAM OpenMATERIAL 3D – Human object class and node hierarchy**  
  https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html

- **OpenX ecosystem context (OpenSCENARIO, OSI integration)**  
  https://www.asam.net/standards/detail/openmaterial/  
  https://www.asam.net/standards/detail/openscenario/v200/  
  https://www.asam.net/standards/detail/osi/

The goal of this phase is to extract the required node structures and naming conventions for the human object, clarify skeleton and articulated part requirements, and identify structural assumptions necessary for downstream simulation integration (OpenX).

---

## Phase 2 – Automated Asset Analysis with Blender + Python

After the research phase, an **asset analyzer** will be developed using Blender Python to:

- Automatically extract skeleton presence and bone hierarchy
- Detect bone lengths and kinematic chains (leg/arm chains)
- Analyze material slots and mesh–bone bindings
- Extract object and collection hierarchy

These analysis outputs will serve as inputs to the rule-based mapping layer.

---

## Phase 3 – Rule-Based Skeleton Classification and ASAM Node Auto-Builder

Using a rule-based system, bones will be automatically classified based heavily on **skin weights and multi-convention aliases**, rather than trusting potentially unreliable names alone. The classifier uses a **binding-decisive primary armature selection** to ensure it builds from the true skeleton across multiple conventions (Rigify, 3ds Max Biped, Mixamo).

Following classification, the ASAM OpenMATERIAL Human node hierarchy will be programmatically constructed within Blender, and classified bones will be automatically mapped to this structure. The builder will **deterministically synthesize** any missing ASAM targets (e.g. eyes, fingers) and execute **skin weight consolidation** for safely handling collapsed source bones (such as unmapped finger joints) to guarantee the final output is a 100% compliant, properly deforming 28-bone human.

---

## Scope Boundary – Out of Scope (Downstream OpenX)

Open Jaywalker's responsibility ends at producing correct, self-consistent ASAM OpenMATERIAL-compliant humans. The following are **explicitly out of scope** — they are the responsibility of the downstream OpenX simulation tooling that consumes these assets:

- Behaviour-aware normalization, joint DOF / motion-limit assignment, and gait-cycle modelling
- Locomotion and root-motion behaviour
- Pedestrian–vehicle interaction and scenario authoring (e.g. road crossing, yielding, hesitation)

These are driven by **OpenSCENARIO** (scenario/behaviour) and **OSI** (simulation interface) on top of the compliant assets this pipeline emits. Phase 1's research records the interface assumptions at that boundary (see [[Standards and Compliance]]); the pipeline itself does not implement them.

---

## Phase 4 – Automation, Testing, and Validation

One of the main project deliverables is a Blender Python–based automation toolkit consisting of:

- Asset analyzer (armature inspector)
- Rule-based skeleton classifier
- ASAM node auto-builder (rig **and** skinned-mesh generation)

This pipeline enables largely automatic and repeatable transformation of human assets from diverse sources into ASAM OpenMATERIAL–compliant humans (rig and skinned mesh), including every character in crowd assets. 

To ensure absolute reliability, the entire pipeline is guarded by a comprehensive suite of **390 automated regression tests** that validate single-character invariance, synthesis logic, and crowd scalability. Additionally, to guarantee the generated `.glb` assets are truly usable in downstream OpenX ecosystems, the toolkit incorporates a deterministic **glTF to OSGB** export path for seamless validation in simulators like esmini.

### Delivery

The toolkit ships two ways:

- **Installable Blender add-on ("Open Jaywalker").** A 3D-Viewport sidebar panel
  with a **Run pipeline → plan summary → Build** workflow. Built with
  `python tools/build_addon.py` into `dist/open_jaywalker-<version>.zip` and
  installed via Blender's *Preferences ▸ Add-ons ▸ Install…* (install the built
  zip, not the repo `addon/` folder).
- **Headless entry point** (`src/pipeline/main.py`) for batch / CI runs: inspects,
  classifies, gates, and builds in one Blender launch, controlled by
  `OPEN_JAYWALKER_AUTO_BUILD` or a `--build` / `--no-build` argument.

See [[Architecture]] §6 for the add-on and build/install details.

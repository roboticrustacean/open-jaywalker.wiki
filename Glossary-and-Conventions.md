# Glossary and Conventions

This glossary defines the core terminology, concepts, and conventions used throughout the **Open Jaywalker** project. It is intended to ensure consistency across documentation, implementation, and research.

---

# 1. Core Concepts

### Automated Pipeline
A structured sequence of processes that transforms input assets into standardized, behavior-ready outputs without manual intervention.

### Rule-Based System
A deterministic system that applies predefined logic (rules) to classify, map, and transform data such as skeleton structures.

### Asset
A 3D model (typically a pedestrian/human) including meshes, materials, armatures, and animations.

### Behavior Model
A system that defines how a pedestrian acts in simulation (e.g., walking, stopping, reacting to vehicles).

### Behavior-Ready
A state where an asset is structurally and semantically prepared for integration into simulation systems.

---

# 2. Skeleton & Rigging Terminology

### Armature
A hierarchical structure of bones used to control deformation and animation of a mesh.

### Bone
A transform node in an armature representing a joint or segment of a skeleton.

### Bone Hierarchy
The parent–child relationships between bones forming a kinematic structure.

### Root Bone
The top-most bone of a skeleton, typically representing global motion.

### Pelvis
The central bone connecting upper and lower body chains.

### Kinematic Chain
A sequence of connected bones representing a limb (e.g., arm or leg).

### Joint
A connection point between bones that defines allowed motion.

### DOF (Degrees of Freedom)
The number of independent movements allowed at a joint (e.g., hinge = 1 DOF, ball joint = 3 DOF).

### Deformation Bones (DEF Bones)
Bones that directly influence mesh deformation.

### Organizational Bones (ORG Bones)
Helper or control bones used in rigging but not directly affecting deformation.

---

# 3. ASAM & OpenX Standards

### ASAM OpenMATERIAL
A standard defining structure, naming, and semantics of 3D assets for simulation.

### Human Object (ASAM)
A predefined structure describing a pedestrian asset, including skeleton and node hierarchy.

### Node Hierarchy
The required structure of nodes (e.g., Root → Spine → Limbs) defined by the standard.

### Naming Convention
Strict naming rules for nodes and bones (e.g., `Upper_Arm_Left`, `Lower_Leg_Right`).

### OpenX Ecosystem
A collection of ASAM standards for simulation interoperability.

### OpenSCENARIO
A standard for defining simulation scenarios and behavior events.

### OSI (Open Simulation Interface)
A standard for communication between simulation components.

---

# 4. Pipeline Components

### Asset Analyzer
A Blender Python tool that extracts structural information from assets.

### Skeleton Classifier
A rule-based system that categorizes bones into semantic groups (e.g., arm, leg, spine).

### Node Auto-Builder
A system that programmatically constructs the ASAM-compliant hierarchy.

### Mapping Layer
The process of assigning classified bones to standardized ASAM nodes.

### Normalization
Adjusting skeleton properties (orientation, scale, semantics) to meet standards.

### Behavior-Aware Normalization
Extending normalization to include simulation-relevant properties such as DOF and motion constraints.

---

# 5. Blender & Technical Terms

### bpy
Blender’s Python API used for scripting and automation.

### Object Hierarchy
The structure of objects and collections in a Blender scene.

### Mesh–Bone Binding
The relationship between mesh vertices and bones (via weight painting).

### Constraint
A Blender feature used to restrict or define bone movement.

### Axis Alignment
Ensuring bones follow consistent orientation conventions (e.g., Y-axis along bone).

---

# 6. Simulation & Behavior Concepts

### Locomotion
Movement behavior such as walking or running.

### Gait Cycle
The sequence of limb movements during walking.

### Phase Relationship
The timing difference between left and right limb movements.

### Root Motion
Movement derived from the root bone rather than animation displacement.

### Interaction Scenario
A predefined situation involving pedestrians and vehicles.

### Edge Case Behavior
Unusual or rare behaviors (e.g., hesitation, sudden direction change).

---

# 7. Project-Specific Terms

### Open Jaywalker
The project implementing the automated pedestrian asset pipeline.

### Inspector Script
A tool that analyzes armatures and outputs structural data.

### Filtered Bones
A cleaned subset of bones used after removing irrelevant or helper bones.

### Skeleton Mapping
The process of matching detected bones to ASAM-defined nodes.

### Standard-Compliant Asset
An asset that satisfies ASAM OpenMATERIAL requirements.

### Behavior-Validated Asset
An asset verified through simulation scenarios.

---

# 8. Development Workflow Terms

### Phase 1 – Research
Study of standards and extraction of requirements.

### Phase 2 – Analysis
Automated extraction of asset structure.

### Phase 3 – Classification
Rule-based identification of skeleton components.

### Phase 4 – Normalization
Preparation of skeleton for simulation use.

### Phase 5 – Interaction Testing
Evaluation of behavior in simulation scenarios.

### Phase 6 – Automation
Finalization of repeatable pipeline tools.

---

# 9. Conventions

### Naming Convention Rules
- Use clear, semantic names
- Follow ASAM naming where applicable
- Use `_Left` / `_Right` suffixes for symmetry

### Coordinate System
- X: Forward
- Y: Side
- Z: Up

### Bone Orientation
- Y-axis aligns with bone direction
- Orientation defined relative to parent hierarchy

### File Organization
- Separate analysis outputs from processed data
- Store intermediate results (e.g., JSON) for debugging

---

# 10. Terms (A–Z)

**A**
- Armature
- Asset Analyzer
- ASAM OpenMATERIAL

**B**
- Behavior Model
- Behavior-Ready
- Bone
- Bone Hierarchy

**C**
- Constraint
- Coordinate System

**D**
- DOF (Degrees of Freedom)
- Deformation Bones

**E**
- Edge Case Behavior

**F**
- Filtered Bones

**G**
- Gait Cycle

**H**
- Human Object (ASAM)

**I**
- Inspector Script
- Interaction Scenario

**J**
- Joint

**K**
- Kinematic Chain

**L**
- Locomotion

**M**
- Mapping Layer
- Mesh–Bone Binding

**N**
- Node Auto-Builder
- Node Hierarchy
- Normalization

**O**
- Open Jaywalker
- OpenSCENARIO
- OpenX Ecosystem
- OSI

**P**
- Pelvis
- Phase Relationship
- Pipeline

**R**
- Root Bone
- Root Motion
- Rule-Based System

**S**
- Skeleton Classifier
- Skeleton Mapping
- Standard-Compliant Asset

**T**
- Terms
- Transformation Pipeline

**W**
- Workflow Phases

---

## Notes

- This glossary is **iterative** and should be updated as new terminology emerges.
- Definitions prioritize **project relevance over generality**.
- When conflicts arise, **ASAM documentation takes precedence**.
# Rule-Based Pedestrian 3D Asset Pipeline for Traffic Simulations

## 1. Project Overview

### 1.1 Objective

The objective of this project is to develop a **Blender + Python–based rule-driven pipeline** that automatically analyzes, classifies, and restructures pedestrian (human) 3D assets according to the **ASAM OpenMATERIAL Human object specification**.

The system aims to replace manual asset correction workflows with a **principle-based, deterministic, and reproducible transformation pipeline** that prepares pedestrian assets for behavior modeling and traffic simulation integration.

The final output will be a modular and version-controlled system capable of transforming heterogeneous human 3D assets into standardized, simulation-ready structures.

---

## 2. Standards and Technical Context

The project is based on the following standards and ecosystems:

- ASAM e.V. – OpenMATERIAL 3D (Human object class)
- OpenSCENARIO (for scenario-driven behavior modeling)
- Open Simulation Interface (OSI) (for simulation interoperability)

The primary focus is structural and semantic compliance with the OpenMATERIAL Human object definition while maintaining compatibility with behavior-driven pedestrian simulation.

---

## 3. Problem Definition

Human 3D assets obtained from different sources often:

- Have inconsistent skeleton hierarchies
- Use arbitrary bone naming conventions
- Lack semantic joint classification
- Are not aligned with simulation standards
- Require extensive manual correction

This project addresses the need for a **rule-based automation system** that:

- Analyzes arbitrary skeleton structures
- Classifies bones based on hierarchy and semantics
- Constructs a standard-compliant node structure
- Normalizes joints for locomotion and behavior integration

---

## 4. Scope

### 4.1 In Scope

- Automated skeleton extraction in Blender
- Rule-based bone classification
- Programmatic construction of ASAM-compliant node hierarchy
- Behavior-aware skeleton normalization (DOF, gait, root motion)
- Pedestrian–vehicle interaction scenario testing
- Reproducible pipeline architecture

### 4.2 Out of Scope

- Physics-based biomechanical simulation
- Machine learning-based animation synthesis
- High-fidelity animation production
- Real-time rendering optimization

---

## 5. System Architecture

The pipeline will be structured into layered modules:

### 5.1 Layer 1 – Asset Parsing

- Detect armature and skeleton presence
- Extract bone hierarchy and parent-child relationships
- Identify bone chains (arms, legs, spine)
- Export structured internal JSON representation

### 5.2 Layer 2 – Rule-Based Classification

- Classify bones using:
  - Naming heuristics
  - Hierarchical patterns
  - Orientation and structural inference
- Identify:
  - Root / Pelvis
  - Spine chain
  - Upper extremities
  - Lower extremities
  - Joint types (knee, hip, ankle, shoulder, etc.)

### 5.3 Layer 3 – ASAM Node Auto-Builder

- Programmatically generate ASAM OpenMATERIAL Human node hierarchy
- Bind classified bones to required node structure
- Enforce naming and structural compliance
- Validate against compliance checklist

### 5.4 Layer 4 – Behavior-Aware Normalization

- Automatic joint DOF inference
  - Knee → hinge
  - Hip → ball joint
- Constraint and axis limit assignment
- Leg chain detection for gait phase modeling
- Root motion normalization
- Standardized pelvis reference alignment

---

## 6. Development Phases and Timeline

### Phase 1 – Standard Analysis (Weeks 2–3)

- Extract OpenMATERIAL Human requirements
- Document mandatory node hierarchy
- Define compliance checklist
- Publish documentation in Wiki

Deliverable:
- Formal compliance specification document

---

### Phase 2 – Skeleton Analyzer Prototype (Weeks 4–5)

- Develop Blender Python script
- Extract bone hierarchy
- Export structured JSON
- Validate on sample assets

Deliverable:
- Functional skeleton extraction module

---

### Phase 3 – Rule-Based Classifier (Weeks 6–7)

- Implement semantic classification engine
- Define rule set for bone inference
- Test across multiple asset types

Deliverable:
- Deterministic classification module

---

### Phase 4 – ASAM Auto-Builder (Weeks 8–9)

- Construct required node hierarchy programmatically
- Enforce structural compliance
- Validate output structure

Deliverable:
- Automated ASAM-compliant builder

---

### Phase 5 – Behavior Normalization (Weeks 10–11)

- DOF assignment
- Constraint normalization
- Gait and locomotion support
- Root motion standardization

Deliverable:
- Behavior-ready skeleton normalization layer

---

### Phase 6 – Simulation Evaluation (Weeks 12–13)

- Implement pedestrian–vehicle interaction scenarios
- Validate compatibility in OpenSCENARIO-based tests
- Evaluate structural and behavioral readiness

Deliverable:
- Evaluation report and scenario demonstrations

---

## 7. Repository Management Strategy

To comply with departmental requirements, the repository will include:

### 7.1 Project Plan
This document will be available in both the repository and Wiki no later than Week 3.

### 7.2 Issues and Milestones
- Milestones defined per development phase
- Issues categorized using labels such as:
  - analysis
  - research
  - design
  - implementation
  - documentation
  - testing

### 7.3 Documentation (Wiki)
The Wiki will include:
- Standard analysis notes
- Compliance checklist
- Architecture documentation
- Rule definitions
- Experiment logs
- Evaluation methodology

---

## 8. Expected Outcomes

By the end of the semester, the project aims to deliver:

1. A modular Blender + Python pipeline
2. Automated ASAM-compliant pedestrian asset restructuring
3. Behavior-ready skeleton normalization
4. Simulation-ready pedestrian assets compatible with OpenSCENARIO
5. A documented and reproducible system

---

## 9. Long-Term Contribution

The resulting system may serve as:

- A foundation for standardized pedestrian asset processing
- A tool for traffic simulation workflows
- A structured basis for future research in rule-based 3D asset normalization

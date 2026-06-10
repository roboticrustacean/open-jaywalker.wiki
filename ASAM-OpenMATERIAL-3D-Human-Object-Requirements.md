## 1. Purpose

This document defines the structural, naming, and hierarchy requirements for implementing a **Human Object Class** compliant with ASAM OpenMATERIAL 3D within the Open Jaywalker project.

---


## 2. Node Hierarchy

The following hierarchy must be implemented exactly as defined.

Bones with a local transform are indicated in the structure by a **(T)**. This is only an indicator in the documentation and must not be contained in the actual node name.

---
<img width="402" height="553" alt="humanbone" src="https://github.com/user-attachments/assets/6ffc74bf-ae32-4ab3-b1f8-4ede0929ff6f" />

> _Figure 1 – Human object hierarchy (© ASAM e.V., used for documentation purposes)._
---

```
Grp_Root
└── Armature_<Name>
    └── Root
        └── Hip (T)
            ├── Lower_Spine (T)
            │   └── Upper_Spine (T)
            │       └── Neck (T)
            │           └── Head (T)
            │               ├── Eye_Left (T)
            │               └── Eye_Right (T)
            │
            ├── Shoulder_Left (T)
            │   └── Upper_Arm_Left (T)
            │       └── Lower_Arm_Left (T)
            │           └── Hand_Left (T)
            │               ├── Full_Fingers_Left (T)
            │               └── Full_Thumb_Left (T)
            │
            ├── Shoulder_Right (T)
            │   └── Upper_Arm_Right (T)
            │       └── Lower_Arm_Right (T)
            │           └── Hand_Right (T)
            │               ├── Full_Fingers_Right (T)
            │               └── Full_Thumb_Right (T)
            │
            ├── Upper_Leg_Left (T)
            │   └── Lower_Leg_Left (T)
            │       └── Foot_Left (T)
            │           └── Full_Toes_Left (T)
            │
            └── Upper_Leg_Right (T)
                └── Lower_Leg_Right (T)
                    └── Foot_Right (T)
                        └── Full_Toes_Right (T)

└── Accessories_<Name>
└── Body_<Name>
└── Clothing_<Name>
└── Hair_<Name>
```

---

## 3. Coordinate System & Bone Orientation

### 3.1 Global Coordinate System

The human object uses a right-handed coordinate system defined as:

- **X-axis** → forward direction
- **Y-axis** → lateral direction
- **Z-axis** → upward direction

The default reference pose for the human model is the **A-pose**.

---

### 3.2 Bone Orientation Rules

Each bone follows a consistent local orientation convention (with exceptions for eye, foot and toe bones):

- The **local Y-axis** aligns with the longitudinal direction of the bone (from parent toward child).
- The **local X-axis** typically points forward relative to the character.
- The local axes remain consistent regardless of whether the bone extends upward, forward, or laterally.
- **Mitten-style Placement:** For `Full_Fingers` targets, the standard explicitly states that the middle finger's position and length must be used to place the bone correctly.

---

### 3.3 Bone Naming and Transform Definition

A bone’s:

- **Name**
- **Position**
- **Orientation**

are defined by the joint location that is closer to the root in the hierarchy.
---
###  What “Closer to the Root” Means

When we say that a bone is defined by the joint "closer to the root", this does **not** refer to which end of the bone is physically higher or lower in 3D space.

It refers to the **hierarchical order** of the skeleton.

Starting from `Root` and following the parent → child chain, the first joint we encounter defines the bone.
---

Example:
```
Root  
└── Hip  
    └── Upper_Arm_Left  
        └── Lower_Arm_Left  
            └── Hand_Left  
```

When traversing from the root:

- We reach the elbow before the wrist.
- Therefore, `Lower_Arm_Left` is defined at the **elbow**, not the wrist.

So “closer to the root” means *closer in the hierarchy graph*, not closer in world-space position.

---

## 4. Naming Conventions

### 4.1 General Rules

- Use **PascalCase with underscores**
- No spaces
- No special characters
- Left/right suffix must be `_Left` / `_Right`

### 4.2 Armature Naming

```
Armature_<CharacterName>
```

Example:

```
Armature_AdultMale01
```

### 4.3 Geometry Containers

| Category      | Format               | Example                    |
|--------------|----------------------|----------------------------|
| Body         | Body_<Name>          | Body_AdultMale01           |
| Clothing     | Clothing_<Name>      | Clothing_CasualOutfit01    |
| Hair         | Hair_<Name>          | Hair_Short01               |
| Accessories  | Accessories_<Name>   | Accessories_Backpack01     |

---

## 5. Mandatory vs Optional Components

### 5.1 Mandatory Components

The following are required for compliance:

- `Grp_Root`
- `Armature_<Name>`
- `Root`
- `Hip`
- Spine chain (Lower_Spine → Upper_Spine → Neck → Head)
- Left/Right full arm chains
- Left/Right full leg chains
- `Body_<Name>`

### 5.2 Spec-Optional Skeleton Subdivisions

The spec's illustrative diagrams collapse some extremities, but its normative
**tables** define these subdivisions explicitly:

- `Eye_Left`, `Eye_Right`
- `Full_Fingers_Left`, `Full_Fingers_Right`
- `Full_Thumb_Left`, `Full_Thumb_Right`
- `Full_Toes_Left`, `Full_Toes_Right`

> **Open Jaywalker policy: always built.** We treat the normative tables as
> authoritative and **always produce all 28 core skeleton bones**, including the
> four pairs above (full §7.3.3 coverage — there are no deferred targets). The ASAM OpenMATERIAL standard deliberately specifies this **"mitten-style" hand hierarchy** (`Full_Fingers`, `Full_Thumb`) rather than individual digits. Currently, when a source rig provides no usable bone for one of these, the builder **naively synthesizes** it (action `create_in_builder`), leaving real fingers as unmapped extra bones. Future work plans an **intelligent finger collapse** path to properly map fully articulated source hands onto the ASAM mitten targets using the real middle finger, ensuring the output hierarchy is always robust and complete. See the [[Research Log]] entry on normative-vs-illustrative interpretation and [[Skeleton Classification Rules]] for the 28-target contract.

### 5.3 Optional Object Containers

The following geometry containers are optional and instantiated only when the
source asset provides the corresponding geometry:

- `Clothing_<Name>`
- `Hair_<Name>`
- `Accessories_<Name>`

---

## 6. Acceptance Criteria

The human object implementation is considered compliant when:

### Structure

- [ ] Node hierarchy fully mapped
- [ ] No missing mandatory joints
- [ ] Correct parent-child relationships

### Naming

- [ ] Naming conventions documented
- [ ] All nodes follow required naming pattern

### Components

- [ ] Mandatory vs optional components identified
- [ ] Optional components documented if omitted


---

## 7. References

- [ASAM OpenMATERIAL 3D Human Structure](https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html)

---

## 1. Purpose

This document defines the structural, naming, and hierarchy requirements for implementing a **Human Object Class** compliant with ASAM OpenMATERIAL 3D within the Open Jaywalker project.

---


## 2. Node Hierarchy

The following hierarchy must be implemented exactly as defined.

Bones with a local transform are indicated in the structure by a **(T)**. This is only an indicator in the documentation and must not be contained in the actual node name.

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

## 3. Naming Conventions

### 3.1 General Rules

- Use **PascalCase with underscores**
- No spaces
- No special characters
- Left/right suffix must be `_Left` / `_Right`

### 3.2 Armature Naming

```
Armature_<CharacterName>
```

Example:

```
Armature_AdultMale01
```

### 3.3 Geometry Containers

| Category      | Format               | Example                    |
|--------------|----------------------|----------------------------|
| Body         | Body_<Name>          | Body_AdultMale01           |
| Clothing     | Clothing_<Name>      | Clothing_CasualOutfit01    |
| Hair         | Hair_<Name>          | Hair_Short01               |
| Accessories  | Accessories_<Name>   | Accessories_Backpack01     |

---

## 4. Mandatory vs Optional Components

### 4.1 Mandatory Components

The following are required for compliance:

- `Grp_Root`
- `Armature_<Name>`
- `Root`
- `Hip`
- Spine chain (Lower_Spine → Upper_Spine → Neck → Head)
- Left/Right full arm chains
- Left/Right full leg chains
- `Body_<Name>`

### 4.2 Optional Components

The following are optional but recommended:

- `Eye_Left`, `Eye_Right`
- `Full_Fingers_Left`, `Full_Fingers_Right`
- `Full_Thumb_Left`, `Full_Thumb_Right`
- `Full_Toes_Left`, `Full_Toes_Right`
- `Clothing_<Name>`
- `Hair_<Name>`
- `Accessories_<Name>`

---

## 5. Acceptance Criteria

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

## 6. References

- [ASAM OpenMATERIAL 3D Human Structure](https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html)

---

**End of Document**
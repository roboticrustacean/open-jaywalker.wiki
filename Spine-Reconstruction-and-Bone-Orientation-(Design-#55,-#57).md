## Overview

How the builder produces a correct, ASAM-compliant **spine** and **bone orientation** from
arbitrary off-the-shelf rigs — including rigs (3ds Max Biped, some Mixamo) whose source
spine bones are short, oddly-oriented "links" rather than end-to-end vertical bones.

Covers three linked decisions, surfaced while converting the `1000idles2` crowd:

1. Mapping a multi-segment source spine to the two ASAM spine bones (issue #55).
2. Bone local-axis orientation (roll) per ASAM (issue #55).
3. Reconstructing the central chain so the spine renders upright (issue #57).

Related: [Skeleton Classification Rules](Skeleton-Classification-Rules),
[Standards and Compliance](Standards-and-Compliance).

## Background: ASAM requirements

The ASAM OpenMATERIAL human geometry spec defines a linear central chain
`Hip → Lower_Spine → Upper_Spine → Neck → Head` and prescribes bone local axes:

> "The y-axis of a bone always follows the bone direction … the z-axis points sidewards …
> the x-axis usually faces forwards. However, foot and toe bones differ: their x-axis points
> upwards."

The y-axis (bone direction) is fixed by head→tail; the **invariant we enforce is that local
Z points sidewards**. X-forward (upright bones) and X-up (feet/toes) both fall out of that
once Y follows the bone.

## 1. Multi-segment spine → two ASAM spine bones

**Problem.** Biped rigs expose a full spine chain (`Spine0..Spine4`). The classifier resolved
`Lower_Spine → Spine0` and `Upper_Spine → Spine3` correctly, but tagged both `review`
(ambiguous), so they were dropped from the build and the builder synthesized a single
collapsed spine.

**Cause.** In `_decision_tag`, a mapping needs both high confidence **and** clear separation
from the runner-up. Adjacent spine segments (`Spine0` vs `Spine1`) score almost identically,
collapsing separation. The existing interchangeability guard only neutralized this for
Blender `.NNN` duplicate twins (`DEF-spine.004` vs `.005`), missing concatenated-digit names.

**Decision.** Generalize the guard: a runner-up is interchangeable when it shares the numbered
stem **or** is another segment of the *same chosen chain* (`spine_chain`). Chain-position
scoring already picks the correct end, so any other segment of the chain is an equivalent
runner-up. The change is a strict superset of the prior check — Rigify single-character output
is unchanged.

**Result.** The lowest spine segment maps to `Lower_Spine`, a higher one to `Upper_Spine`,
both as `direct_map` from real source geometry. Intermediate segments become preserved extras
(non-core), never inserted into the core chain.

## 1b. Single-segment spine → two ASAM spine bones

**Problem.** Some simple rigs (like Mixamo) provide only a single spine bone, but the ASAM core hierarchy explicitly requires both `Lower_Spine` and `Upper_Spine`. The builder cannot leave a required target unmapped.

**Decision.** When the classifier detects that a single source bone maps to the entire spine span, it assigns the `split_in_builder` action. The builder then geometrically splits this lone bone at its midpoint, mapping the lower half to `Lower_Spine` and the upper half to `Upper_Spine`. 

**Result.** A single-spine rig is fully and correctly mapped to the 28-target ASAM skeleton without introducing new, inert synthesized bones for the missing spine target. The split perfectly replicates the original bone's combined length and orientation.

## 2. Bone orientation (roll)

**Problem.** The builder set bone head/tail but never roll, so every generated bone used
Blender's default roll — visually twisted local axes.

**Decision.** Apply ASAM's convention deterministically: roll every generated bone (mapped and
synthesized) so its **local Z aligns to the world side axis** (`EditBone.align_roll`), using the
side axis from `placement_metadata`. Source roll is *not* preserved — per the project's
source-of-truth hierarchy, the ASAM spec overrides artist roll. Uniform Z-sideward reproduces
the spec including the foot/toe X-up case (a forward-pointing foot bone with Z sideward gets
X up automatically).

## 3. Central-chain spanning (span vs. insert extras)

**Problem.** After (1) and (2), Biped spine/neck/head bones still rendered as short
forward-pointing stubs with large vertical gaps, because `direct_map` copies the short source
"link" geometry verbatim. Biped models these bones as short flat plates, not vertical segments.

**Spec ambiguity.** ASAM permits custom bones ("Custom object parts may be added … but all
custom parts shall adhere to the specified structure principle") but is **silent** on whether
extras may be inserted *between* core bones in the hierarchy.

**Decision: span, do not insert.** Reconstruct the central chain so each bone's **tail reaches
its child's head** (`Hip→Lower_Spine.head`, `Lower_Spine→Upper_Spine.head`,
`Upper_Spine→Neck.head`, `Neck→Head.head`; `Head` extends up by its default length). Keep
each **head on the real source joint**. Hip is included for full `Root→Hip→Lower_Spine`
continuity — a no-op for the centered-pelvis path (which already snaps Hip's tail to
Lower_Spine's head) and tail-only, so pelvis/leg joints and the special resolution paths
(centered pelvis pair, spine-root pivot reconcile) stay intact.

| Option | Verdict |
|--------|---------|
| **Span core bones to child joints** | **Chosen.** Upright, continuous spine; keeps the exact core hierarchy (`Upper_Spine` stays a *direct* child of `Lower_Spine`); unambiguously compliant; no extra bones. |
| Insert intermediate source spines into the chain | Rejected. Makes `Upper_Spine` a grandchild of `Lower_Spine`, betting on the spec's ambiguous between-core-extras reading; breaks the shipped direct-parenting contract. |
| Preserve more spines as extras to "fill" visually | Rejected. Doesn't fix orientation or lengthen core bones; clutters the rig. |
| Status quo (copy source verbatim) | Rejected. Produces the short forward-nub spine. |

**Deform safety.** Only tails move, never heads. At rest pose Blender's armature deform is
identity regardless of bone length/direction (`M_pose · M_rest⁻¹ = I` when pose == rest), so
the static skinned result is unchanged. Animation semantics change, but rig/skeleton behavior
(gait, DOF) is downstream OpenX scope, not this project's.

## Invariants preserved

- The 28 ASAM core targets and their direct-parent hierarchy are unchanged.
- Single-character (Rigify) assets stay effectively unchanged: the classifier change is a
  superset of the prior guard; Rigify spine bones already run end-to-end, so spanning is
  near-identical to their source geometry.
- Each character is built only from its own source bones (no cross-character mixing).

## References

- Issues: [#55](https://github.com/roboticrustacean/open-jaywalker/issues/55) (spine demotion
  + roll), [#56](https://github.com/roboticrustacean/open-jaywalker/issues/56) (single-spine
  split — implemented), [#57](https://github.com/roboticrustacean/open-jaywalker/issues/57)
  (spanning decision).
- ASAM OpenMATERIAL 3D human geometry:
  https://asam-ev.github.io/OpenMATERIAL-3D/asamopenmaterial/latest/specification/07_geometry/object-human/human-index.html

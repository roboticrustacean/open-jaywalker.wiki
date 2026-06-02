# Open Jaywalker – Project Wiki

Welcome to the Open Jaywalker project wiki. This wiki provides high-level documentation for the automated human-asset conversion pipeline that produces ASAM OpenMATERIAL-compliant humans for use in OpenX-based simulation workflows.

## Project Overview

Open Jaywalker focuses on building a rule-based, automated pipeline for converting arbitrary off-the-shelf humanoid rigs (any rigging convention, single-character or crowd) into ASAM OpenMATERIAL-compliant humans — rig **and** skinned mesh — that are correct and self-consistent.

The system is designed to eliminate manual asset fixing and replace it with a principle-based, repeatable, and scalable automation framework.

## Scope

Open Jaywalker's responsibility ends at producing compliant, self-consistent human assets. Behaviour modelling, gait, locomotion, and pedestrian–vehicle interaction are **out of scope** — those are the responsibility of the downstream OpenX simulation tooling (OSI / OpenSCENARIO) that consumes these assets.

## Key Components

- Blender + Python asset analysis
- Rule-based skeleton classification
- ASAM OpenMATERIAL Human node auto-generation
- Crowd decomposition (one multi-character armature → per-character ASAM humans)

## Documentation Sections

- [[Project Plan]]
- [[Architecture]]
- [[Standards and Compliance]]
- [[Skeleton Classification Rules]]

## External Standards

- ASAM OpenMATERIAL 3D  
- OpenSCENARIO  
- Open Simulation Interface (OSI)

## Repository

Main repository:  
https://github.com/roboticrustacean/open-jaywalker

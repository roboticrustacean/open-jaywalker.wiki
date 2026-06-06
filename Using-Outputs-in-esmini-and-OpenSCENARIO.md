# Using Outputs in esmini / OpenSCENARIO

Open Jaywalker produces **ASAM OpenMATERIAL 3D-compliant humans** and exports them as
`.glb` (glTF). glTF is the canonical, portable output: ASAM OpenMATERIAL 3D is itself
glTF-based, and almost every downstream tool can ingest it.

This page covers how to take that `.glb` into [esmini](https://github.com/eclipse/esmini),
the de-facto open-source OpenSCENARIO/OpenDRIVE player, for visual validation.

> **There is no "official OpenX simulator."** ASAM publishes *standards*
> (OpenSCENARIO, OpenDRIVE, OSI, OpenMATERIAL), not a reference player. esmini is
> community/Volvo-originated; CARLA is another consumer and uses Unreal assets, not
> `.osgb`. Each simulator chooses its own runtime model container.

> **Boundary note.** esmini positions the model along the scenario path; it does **not**
> drive the ASAM rig. Gait, locomotion, and pedestrian/vehicle behaviour belong to the
> OpenSCENARIO/OSI layer — see [[Standards and Compliance|Standards-and-Compliance]].
> Open Jaywalker stops at producing the correct, self-consistent asset.

## Why a conversion step is needed

OpenSCENARIO does **not** define a 3D model file format — a scenario references an
entity's model by name/property and leaves the container to the consuming simulator.
esmini renders through OpenSceneGraph, which ingests the `.osgb` (OpenSceneGraph Binary)
format. So running an Open Jaywalker character in esmini is a one-step conversion on the
**consumer** side; the pipeline's canonical `.glb` output never changes.

## 1. Find the exported `.glb`

After a build, the builder writes (under the asset's output directory):

- Single character / monolithic crowd: `<asset_name>_asam.glb`
- Per-character crowd export: one `.glb` per character under `<asset_dir>/glb/`

## 2. Install `osgconv`

`osgconv` ships with [OpenSceneGraph](https://github.com/openscenegraph/OpenSceneGraph).
Install it and make sure `osgconv` is on your `PATH` (or note its full path).

## 3. Convert `.glb` → `.osgb`

Use the repo helper (`tools/glb_to_osgb.py`), which converts one or many files:

```bash
python tools/glb_to_osgb.py path/to/character_asam.glb
# whole crowd folder:
python tools/glb_to_osgb.py path/to/asset/glb/*.glb --outdir path/to/asset/osgb
# explicit osgconv location:
python tools/glb_to_osgb.py character_asam.glb --osgconv "C:/OpenSceneGraph/bin/osgconv.exe"
```

`osgconv` is resolved in this order: `--osgconv` argument → `OSGCONV` environment
variable → `osgconv` on `PATH`. The equivalent raw command is simply:

```bash
osgconv character_asam.glb character_asam.osgb
```

The helper is an **unsupported downstream convenience** — it is intentionally **not**
part of the Blender add-on or the core build path (see
[issue #86](https://github.com/roboticrustacean/open-jaywalker/issues/86)).

## 4. Use the model in a scenario

1. Copy the `.osgb` into `esmini-demo/resources/models/`.
2. Point the pedestrian entity at it in your `.xosc`:

```xml
<Pedestrian name="pedestrian_adult" pedestrianCategory="pedestrian">
  <BoundingBox>
    <Center x="0.0" y="0.0" z="0.9"/>
    <Dimensions width="0.5" length="0.6" height="1.8"/>
  </BoundingBox>
  <Properties>
    <Property name="type" value="pedestrian"/>
    <!-- your converted model -->
    <Property name="model" value="character_asam.osgb"/>
  </Properties>
</Pedestrian>
```

3. Run esmini:

```bash
esmini --headless --osc your_scenario.xosc
```

## See also

- [[Standards and Compliance|Standards-and-Compliance]] — the OpenSCENARIO/OSI boundary.
- [issue #52](https://github.com/roboticrustacean/open-jaywalker/issues/52) — validating
  outputs against OpenSCENARIO simulators.
- [issue #86](https://github.com/roboticrustacean/open-jaywalker/issues/86) — the
  `.osgb` export design decision.

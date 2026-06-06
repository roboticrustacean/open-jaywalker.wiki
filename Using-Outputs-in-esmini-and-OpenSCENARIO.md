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
format. So running an Open Jaywalker character in esmini is a format conversion on the
**consumer** side; the pipeline's canonical `.glb` output never changes. In practice this
is usually a two-hop `.glb → .obj → .osgb` (see the plugin caveat below).

## 1. Find the exported `.glb`

After a build, the builder writes (under the asset's output directory):

- Single character / monolithic crowd: `<asset_name>_asam.glb`
- Per-character crowd export: one `.glb` per character under `<asset_dir>/glb/`

## 2. Install `osgconv`

`osgconv` ships with [OpenSceneGraph](https://github.com/openscenegraph/OpenSceneGraph).
On Windows, a convenient option is a prebuilt OSG **3.6.x** package (match esmini's OSG
major version to avoid `.osgb` serialization mismatches); unzip it and note the path to
`bin/osgconv.exe` (the same `bin/` also gives you `osgviewer.exe`, handy below).

> ⚠️ **Stock `osgconv` builds cannot read `.glb`.** OpenSceneGraph reads a format only if
> it has a plugin for it, and typical Windows prebuilds ship **no glTF (or assimp)
> reader** — only `.fbx`, `.obj`, `.3ds`, etc. A direct `.glb` conversion then fails
> with:
>
> ```
> Could not find plugin to read objects from file "..._asam.glb"
> ```
>
> Check your build first: `osgconv --formats` and look for `gltf`/`glb` in the readable
> list. If it is absent, use the **`.glb → .obj → .osgb`** route below.

## 3. Convert to `.osgb`

### Recommended portable route: `.glb → .obj → .osgb`

`.obj` is read by every OSG build and **preserves metres**, giving a correctly-scaled
human. Export `.obj` from Blender, then run the helper (or `osgconv`) on it.

Headless Blender export (does not disturb an open Blender session):

```bash
blender --background --factory-startup --python-expr "import bpy,sys; bpy.ops.wm.read_factory_settings(use_empty=True); bpy.ops.import_scene.gltf(filepath=r'character_asam.glb'); bpy.ops.wm.obj_export(filepath=r'character_asam.obj', export_materials=True)"
```

Then convert with the repo helper — it passes any osgconv-readable input straight
through, so it works on `.obj`/`.fbx`, not only `.glb`:

```bash
python tools/glb_to_osgb.py character_asam.obj --osgconv "C:/OSG/bin/osgconv.exe" --outdir "/path/to/esmini-demo/resources/models"
```

`osgconv` is resolved in this order: `--osgconv` argument → `OSGCONV` environment
variable → `osgconv` on `PATH`. The equivalent raw command is `osgconv input.obj out.osgb`.

### Direct route (only if your osgconv has a glTF plugin)

```bash
python tools/glb_to_osgb.py character_asam.glb --osgconv "C:/OSG/bin/osgconv.exe"
```

The helper is an **unsupported downstream convenience** — it is intentionally **not**
part of the Blender add-on or the core build path (see
[issue #86](https://github.com/roboticrustacean/open-jaywalker/issues/86)).

### Quick check before wiring a scenario

```bash
osgviewer character_asam.osgb     # ships with OSG; renders the model standalone
```

## 4. Use the model in a scenario

1. Copy the `.osgb` into `esmini-demo/resources/models/`.
2. Point the pedestrian entity's `model3d` attribute at it. esmini's bundled
   `pedestrian.xosc` defines the pedestrian inline (OpenSCENARIO 1.1) — copy it and
   change one attribute:

```xml
<Pedestrian mass="80" model="EPTa" name="pedestrian_adult"
            pedestrianCategory="pedestrian"
            model3d="../models/character_asam.osgb">
  ...
</Pedestrian>
```

3. Run esmini (windowed to see the mesh; headless validates parsing only — it does not
   load the visual model):

```bash
esmini --window 100 100 1100 750 --osc resources/xosc/your_scenario.xosc
esmini --headless --osc resources/xosc/your_scenario.xosc
```

esmini logs the model it loaded and the bounding box it derived, e.g.
`Adjusted pedestrian_adult bounding box to model character_asam.osgb ... lwh: 0.37, 1.09, 1.78`
— a ~1.78 m human is the expected, correctly-scaled result.

## End-to-end validation findings (2026-06-06)

Verified with the `openmatexamplehuman` build (`openmatexamplehuman_asam.glb`), esmini
v3.2.1, and an OSG 3.6.5 Windows prebuild. Results:

| Step | Outcome |
| --- | --- |
| `tools/glb_to_osgb.py` resolves + invokes `osgconv` | ✅ works; clean non-zero exit on failure |
| Direct `.glb → .osgb` | ❌ "Could not find plugin to read objects" — no glTF plugin in the build |
| `.glb → .obj → .osgb` | ✅ correct scale (bbox `lwh 0.37, 1.09, 1.78`, centre `z=0.89`), Z-up, ground-anchored |
| `.glb → .fbx → .osgb` | ⚠️ loads, **but ~100× too large** (bbox `~190×200×200`) from Blender's FBX cm/m scaling |
| esmini loads model + runs scenario | ✅ ran to `QuitCondition`, exit 0 |

**Scale:** prefer the `.obj` intermediate; it preserves metres. If you use FBX, correct
the unit scaling (e.g. Blender FBX `apply_unit_scale` / `global_scale`, or `osgconv -s 0.01`).

**Textures:** glTF embeds textures inside the `.glb`; on import Blender **packs** them
(no file on disk). The default `.obj` export writes a `.mtl` that references texture
files that were never unpacked, so the resulting `.osgb` renders **untextured**. This is
a conversion-route artifact, **not** a problem with the ASAM asset (the `.glb` itself is
correctly textured — confirmed by re-importing it into Blender). To carry textures
through:

- unpack/save images to disk next to the `.obj` before converting (so `.mtl` paths
  resolve), **or**
- use an FBX export with embedded textures (`embed_textures=True`, `path_mode='COPY'`)
  and fix the scale, **or**
- use an `osgconv` built with a glTF plugin (carries embedded textures + metres in one hop).

Texture/visual fidelity in the simulator is consumer-side polish and outside Open
Jaywalker's asset-correctness mandate — the canonical `.glb` deliverable is textured and
metres-correct.

## See also

- [[Standards and Compliance|Standards-and-Compliance]] — the OpenSCENARIO/OSI boundary.
- [issue #52](https://github.com/roboticrustacean/open-jaywalker/issues/52) — validating
  outputs against OpenSCENARIO simulators.
- [issue #86](https://github.com/roboticrustacean/open-jaywalker/issues/86) — the
  `.osgb` export design decision.

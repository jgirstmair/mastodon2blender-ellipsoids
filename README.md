# Mastodon → Blender: ellipsoids instead of spheres

Patch for **[mastodon-blender-view 0.3.4](https://gitlab.mn.tu-dresden.de/pol-microscopy-image-analysis/mastodon2blender-ellipsoids/-/raw/main/mastodon-blender-view-0.3.4-ellipsoids.jar?inline=false)** (Fiji / Mastodon, Tomancak Lab update site).
With this patch, Mastodon spots are shown in Blender as real, oriented ellipsoids instead of their bounding spheres.

Date: 2026-12-11 · tested with Blender 5.3.1  

<img src="https://gitlab.mn.tu-dresden.de/pol-microscopy-image-analysis/mastodon2blender-ellipsoids/-/raw/main/Mastodon-Blender-ellipsoids.png?ref_type=heads&inline=false" width="700" alt="Spheres vs. ellipsoids">

---

## 1. Starting point (Aim)

The Blender bridge (`mastodon-blender-view`) has three ways to send data to Blender:

| Mode | Data sent per spot |
|---|---|
| *Export CSV for Blender* | position, timepoint, parent, colors, **one** radius |
| *New Blender View (advanced visuals)* | same as above (same CSV) |
| *New Blender View (Linked to Mastodon)* | position and color only, **no size** |

The exported radius is `sqrt(spot.getBoundingSphereRadiusSquared())`. That is the radius of the **bounding sphere**, i.e. the longest semi-axis.
In the Blender template `csv/empty_with_geometry_nodes.blend`, the node group `spheres` places a unit ico sphere on each point. It scales the sphere **uniformly** by `radius × Variable sphere radius factor` and leaves the rotation input unconnected. As a result, the shape and orientation of the ellipsoids are lost.

## 2. Implementation

In Mastodon, each spot is defined by a center μ and a symmetric 3×3 **covariance matrix** Σ. The ellipsoid is

    (x − μ)ᵀ Σ⁻¹ (x − μ) = 1

With the eigendecomposition Σ = V · diag(λ₁, λ₂, λ₃) · Vᵀ:

- **semi-axes** = √λᵢ
- **axis directions** = columns of V (a rotation matrix if det V = +1)

Scaling a unit sphere by √λ and then rotating it by V gives exactly this ellipsoid. A per-instance scale and rotation is exactly what Blender's *Instance on Points* node accepts.

## 3. Changes

Two files are changed in total (see `mastodon-blender-view-ellipsoids.patch`).

### 3.1 Java: `src/main/java/org/mastodon/blender/csv/GraphToCsvUtils.java`

- The CSV header gains six columns:
  `id, label, timepoint, x, y, z, radius, cxx, cxy, cxz, cyy, cyz, czz, parent_id, <color columns…>`
- A new method, `writeCovariance()`, calls `spot.getCovariance(double[3][3])` and writes the six independent entries of the symmetric matrix.
- The `radius` column is kept, so older scripts keep working.

### 3.2 Python: `src/main/resources/csv/read_csv.py`

Mastodon runs this script when it starts Blender.

1. **Reading:** The covariance columns are parsed as `float`. Otherwise the script's default type, `str`, would apply.
2. **Normalization:** `normalize()` centers the positions and scales them by a factor *f*. The function now returns *f*, and the covariance is scaled by *f²* so that the ellipsoids match the scene.
3. **`compute_ellipsoids()`:**
   - `numpy.linalg.eigh` computes the eigenvalues and eigenvectors for all spots in one vectorized call.
   - If det V < 0, one axis is flipped so that V is a proper rotation.
   - semi-axes = √max(λ, 0); the rotation is converted to a quaternion with `mathutils.Matrix.to_quaternion`.
4. **New point attributes on the mesh:**
   - `axes` (`FLOAT_VECTOR`): the three semi-axes (in normalized scene units)
   - `ellipsoid_shape` (`FLOAT_VECTOR`): semi-axes divided by the bounding-sphere radius `radius`, so the largest component is 1
   - `orientation` (`QUATERNION`): the rotation
5. **`enable_ellipsoids_in_node_groups()`:** rewires the `spheres` node group at runtime instead of relying on a modified .blend template. This way the patch works with the default template **and with custom CSV templates** set in the plugin settings ("Advanced Visuals" template).
   - **Template-independent principle:** The templates size their spheres by the `radius` attribute, but each one does it differently. The default template uses the *Scale* input of *Instance on Points*; a custom template may use e.g. a downstream *Scale Instances* node, a sphere-radius input or a time falloff. The patch leaves all of that untouched. It only **multiplies** the existing *Instance on Points* scale (or its unlinked default of 1) by `ellipsoid_shape` and connects `orientation` to the *Rotation* input. Every sphere of bounding radius *r* thus becomes the ellipsoid with semi-axes `axes`, whatever size settings the template applies on top.
   - New nodes: an extra *Group Input*, *Named Attribute* `ellipsoid_shape` and `orientation`, one *Boolean Math* (AND), one *Switch* each for the shape (vector; false = (1, 1, 1)) and the rotation, and one *Vector Math* (multiply).
   - Ellipsoids are shown when `ellipsoid_shape` exists **and** *Show ellipsoids* is on. Otherwise the shape is (1, 1, 1) and the rotation is identity, i.e. the original spheres.
   - A new modifier input, **"Show ellipsoids"** (default: on), is added to `show spheres and tracks` and passed through to `spheres`.
   - The function does nothing (and only prints a message) if the node groups `spheres` / `show spheres and tracks` or an *Instance on Points* node are missing, or if the template already uses the *Rotation* input. The import then runs as before.
   - A node named `ellipsoid shape` marks an already rewired group, so the function never rewires it twice.
   - The rewiring runs **before** the mesh and its modifier are created. Otherwise the modifier does not pick up the default value of the new input (found during testing and fixed).
   - **Revision history:** The first version wired the scale directly as `axes × Radius factor`. That relied on the layout of the default template and failed with a custom "Advanced Visuals" template, where *Instance on Points* has no scale link (it scales later with *Scale Instances*). The script printed "unexpected node group layout" and kept spheres. The current, multiplicative version fixes this.
6. **Backward compatible:** If the covariance columns are missing (old CSV), nothing is rewired and everything works as before.

Not changed: the .blend templates, the tracks, and the *Linked to Mastodon* mode. Supporting that mode would require extending the gRPC interface (`proto/`) and the add-on (`blender-addon/mb_scene.py`).

## 4. How the JAR was built

- **Source:** tag `mastodon-blender-view-0.3.4` from https://github.com/mastodon-sc/mastodon-blender-view, checked against the JAR from Fiji. `read_csv.py` has the same content (only the line endings differ), and `empty_with_geometry_nodes.blend` is byte-identical.
- **No Maven build:** Neither `maven.scijava.org` nor Maven Central was reachable from the build environment, so only the changed class was compiled:
  - `javac --release 8` (same as the original: class file version 52) against the Fiji JARs (`mastodon-1.0.0-beta-37-SNAPSHOT`, `mastodon-graph`, `mastodon-collection`, …).
  - The supertypes that were not available, from imglib2 (`RealLocalizable`, `RealPositionable`, `EuclideanSpace`) and BDV (`Style`, `AbstractStyleManager`), were replaced by minimal **compile-time stubs**. The stubs are **not** in the JAR.
  - **Bytecode check:** All method references in the new class (`javap -c`) were compared with those in the original class. The only new ones are `Spot.getCovariance([[D)V`, which exists in Mastodon with exactly this signature, and the class's own `writeCovariance`. The other differences are ordinary javac variations (`Objects.requireNonNull` instead of `getClass`) and change nothing functionally.
- **JAR:** a copy of the original JAR with only two entries replaced:
  `org/mastodon/blender/csv/GraphToCsvUtils.class` and `csv/read_csv.py`.
  The other 134 entries are unchanged (the JAR is not signed).

## 5. Tests

Test data: `PMU0013_4thRep_SD210926_Cis_10uM_48h_Pos1_Channel638_STARDIST.mastodon`. Blender 5.3.1 (`bpy` 5.3.1, the same version as the portable Windows Blender).

1. **Real spot data:** Without a running Mastodon, `model.raw` was read directly from the .mastodon file (a ZIP archive). Format: Java block data, 84 bytes per spot = position (3 × double), timepoint (int), covariance (6 × double, order xx, xy, xz, yy, yz, zz), bounding-sphere radius² (double). The links follow (16 bytes: from, to, outIndex, inIndex).
   - 5968 spots, 5290 links, timepoints 0–13, semi-axes 0.50–10.60.
   - **Covariance order confirmed:** The largest eigenvalue equals the stored bounding-sphere radius² (max. relative deviation 1.9·10⁻¹⁵).
   - From this data, a CSV in the new export format was written, with random test colors in the color column.
2. **Import as Mastodon does it:** Open the template `empty_with_geometry_nodes.blend` from the JAR, set the environment variables `MASTODON_BLENDER_CSV_FILE` / `MASTODON_BLENDER_TAG_SET`, and run `read_csv.py` (as `StartBlenderWithCsvAction` does).
3. **Geometry measured:** The evaluated geometry (depsgraph, *Realize Instances*) was checked vertex by vertex.
   - Against the generated attributes: max. relative deviation 3.3·10⁻⁶.
   - **Independently against the original covariance** (Mahalanobis radius of every vertex = 1): max. deviation 5.6·10⁻⁶ (tp 0), 3.7·10⁻⁶ (tp 7), 4.6·10⁻⁶ (tp 13). This is float32 precision.
4. **Custom "Advanced Visuals" template** (`default_empty.blend`, saved with Blender 4.1; uses *Scale Instances*, sphere radius, time falloff, random displacement, cropping, fog and area lights):
   - For the measurement, *Sphere Displacement* was set to 0, tracks were switched off and the crop box widened. The other settings stayed at the template's values.
   - Show ellipsoids **on**: every object has exactly the shape and orientation of its Mastodon ellipsoid (the Mahalanobis radius is constant over each object's vertices to within 1.1·10⁻⁵, tp 0 and tp 7). The size relative to Mastodon is 1.0000 for all spots at the template's default settings.
   - Show ellipsoids **off**: spheres with the bounding radius as before (same check against a sphere, deviation ≤ 7.6·10⁻⁶).
5. **Old-format check:** A CSV without covariance columns runs without errors with both templates. The node group is left untouched, and spheres appear as before.
6. **Test from the built JAR:** `read_csv.py` and the default template were extracted from the finished JAR, and tests 3–5 were repeated, with identical results.
7. **Visual checks:**
   - `vergleich_kugeln_vs_ellipsoide_tp0.png`: default template, previous bounding spheres (left) vs. ellipsoids (right). Rendered with Cycles and a test camera, because the template's camera did not frame the data.
   - `vergleich_deine_vorlage_tp0.png`: the custom template with its own camera, lights and displacement, Show ellipsoids off (left) vs. on (right).

8. **Real run in Fiji (2026-12-11):** Fiji (Mastodon, Tomancak Lab update site) with the patched JAR → *New Blender View (advanced visuals)* → Blender 5.3.1 portable on Windows, using the custom "Advanced Visuals" template. The ellipsoids were displayed correctly. This confirms the Java export end to end.

**Not tested in Fiji:** the run with the default template (`<default>`) and *Export CSV for Blender*. Both use the same Java exporter and the same `read_csv.py`, and the default template passed tests 3, 5 and 6 above. They are therefore expected to work.

## 6. Installation

1. Close Fiji.
2. **Move** `Fiji.app/jars/mastodon-blender-view-0.3.4.jar` out of the folder and keep it as a backup. Do not leave it in place, or both versions will be loaded.
3. Copy `mastodon-blender-view-0.3.4-ellipsoids.jar` into `Fiji.app/jars/`.
4. Start Fiji. In Mastodon, use *New Blender View (advanced visuals)* or *Export CSV for Blender* as usual.
5. In Blender: object `mesh` → modifier → turn **Show ellipsoids** on or off. All existing size settings of the template (e.g. *Variable sphere radius factor*, *Sphere Radius*, *Time Size Falloff*) apply to the ellipsoids as they did to the spheres.
   - With *Use fixed sphere size* (default template), all objects get the same longest semi-axis but keep their shape and orientation. Switch *Show ellipsoids* off to get the previous equal-sized spheres.
   - *Max Performance [CYCLES]* (custom template) renders the spots as a point cloud, not as instanced meshes. Points can only be round, so this mode still shows spheres.

**Fiji updater:** The updater detects the change and would restore the original. When updating, leave `mastodon-blender-view` at *keep as-is*. To undo the patch, put the backup back.

## 7. Ellipsoid size 1:1 with Mastodon

The size settings of the templates still apply to the ellipsoids. With the settings below, every ellipsoid has exactly the size, shape and orientation of the spot in Mastodon (measured, see section 5).

**Default template** (`<default>`)

| Setting | Value for 1:1 size |
|---|---|
| *Use fixed sphere size* | off |
| *Variable sphere radius factor* | **1.0** (default) |

The size is `Variable sphere radius factor × Mastodon size`.

**Custom "Advanced Visuals" template** (as tested, `default_empty.blend`)

The size is calculated as

    size = Sphere Radius × 2 × exp(−timepoint × Time Size Falloff / 100) × Mastodon size

| Setting | Value for 1:1 size | Note |
|---|---|---|
| *Sphere Radius* | **0.5** (default) | 0.5 × 2 = 1 |
| *Time Size Falloff* | **0** | any other value shrinks spots at later timepoints (visual effect, not the real size) |
| *Sphere Displacement* | **0** | for exact shapes; otherwise noise dents the surface (size and orientation stay correct) |
| *Sphere Resolution* | as high as practical | at 2, each ellipsoid has only 42 vertices and looks faceted |

With these settings (displacement 0), the measured size factor was 1.0000 for every spot.

**Units:** `read_csv.py` centers the dataset and scales it to a few Blender units. Positions and ellipsoids are scaled by the same factor, so proportions, distances and cell sizes match Mastodon exactly. However, 1 Blender unit is **not** 1 µm.

## 8. Files

| File | Content |
|---|---|
| `mastodon-blender-view-0.3.4-ellipsoids.jar` | patched plugin JAR for Fiji |
| `mastodon-blender-view-ellipsoids.patch` | source diff against tag 0.3.4 (`git apply`), e.g. for a pull request to mastodon-sc/mastodon-blender-view |
| `vergleich_deine_vorlage_tp0.png` | comparison image, custom "Advanced Visuals" template, timepoint 0 |

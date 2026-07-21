# RelativeMovementPlugin

A [Fiji](https://fiji.sc/) plugin that estimates the **relative movement** of objects inside a moving biological container, from fluorescence microscopy time-lapse sequences.

The plugin ports the MATLAB pipeline developed by the [SCIAN Lab](https://scian.cl/) (Universidad de Chile) to an open-source, GUI-driven tool. It contains two independent tools:

| Tool | Container geometry | Typical use case |
|------|--------------------|-----------------|
| **NucTrack** | 1D — tubular organelle | Nucleoids inside mitochondria |
| **CellTrack** | 2D — polygonal tissue mesh | Deep cells inside the killifish EVL |

Both tools subtract the displacement of the container from each tracked object, exposing the true internal movement that would otherwise be confounded with whole-organelle drift.

---

## Features

**NucTrack (1D)**
- Reads segmentation stacks (`segmito.tif`) and MTrackJ trajectory files (`.mdf`)
- Extracts the mitochondrial skeleton frame-by-frame using the Howe gradient transform + morphological thinning with MATLAB-exact LUTs
- Projects each nucleoid onto the skeleton and computes geodesic distances to both endpoints (A, B) and the midpoint
- Generates:
  - `tabla_resultados.csv` — 25-column table with relative positions and geodesic distances
  - `tabla_velocidades_*.csv` — nucleoid and organelle velocities (px/s and nm/s)
  - RGB TIFF stacks — skeleton, contour, nucleoid markers, projections, IDs
  - PNG kymographs — intensity, discrete variable-length, discrete fixed-length
  - `calcetin3_20px.tif` — colour-coded section map

**CellTrack (2D)**
- Reads two CSV files: EVL vertex trajectories (3D, µm) and deep-cell trajectories
- Builds a Delaunay triangulation over EVL vertices at *t* = 0
- Computes barycentric coordinates via Moore–Penrose pseudoinverse (SVD)
- Subtracts interpolated tissue drift from each cell's trajectory
- Outputs a CSV with drift-corrected 3D trajectories

---

## Requirements

- [Fiji](https://fiji.sc/) (any distribution; tested on Fiji with Java 8 and Java 21)
- MTrackJ plugin (included in Fiji) — for generating `.mdf` track files in the 1D case

---

## Installation

1. Download `RelativeMovementPlugin-1.0.0.jar` from the [Releases](../../releases) page.
2. Copy the file to the `plugins/` folder inside your Fiji installation:
   - **Windows:** `C:\Users\<you>\Fiji.app\plugins\`
   - **macOS:** `/Applications/Fiji.app/plugins/`
   - **Linux:** `~/Fiji.app/plugins/`
3. Start (or restart) Fiji.
4. The tools appear under **Plugins › Tracking › NucTrack** and **Plugins › Tracking › CellTrack**.

---

## Usage

### NucTrack (1D)

**Required input files** (all in the same folder):

| File | Description |
|------|-------------|
| `segmito.tif` | Binary or labelled segmentation of the mitochondrion — multiframe TIFF |
| `tracks.mdf` | MTrackJ track file with nucleoid coordinates (0-based, as exported by MTrackJ) |
| `nuc.tif` *(optional)* | Raw fluorescence channel — required only for the intensity kymograph |

**Steps:**
1. Open Fiji → **Plugins › Tracking › NucTrack**.
2. Click **Load segmito.tif** and select your segmentation stack.
3. Click **Load tracks.mdf** and select your MTrackJ file.
4. *(Optional)* Load additional raw-channel images for preview.
5. Use the frame navigation slider to verify that tracks are aligned with the segmentation.
6. Select an output folder and click **Run**.

All output files are written to the selected folder. Processing two 5-frame samples takes ~0.6 s on typical desktop hardware.

#### Output files

```
output_folder/
├── tabla_resultados.csv          # relative positions & geodesic distances (25 columns)
├── tabla_velocidades_v2.csv      # nucleoid velocities (px/s, nm/s)
├── tabla_velocidades_mito_v2.csv # organelle landmark velocities
├── skeleton.tif                  # skeleton overlay (purple)
├── skeleton_mito.tif             # skeleton + organelle contour (magenta)
├── skeleton_nucs.tif             # skeleton + nucleoid markers (green)
├── skeleton_mito_cent.tif        # skeleton + centroid markers (white)
├── skeleton_mito_cent_nucsp.tif  # skeleton + centroid + projection markers (teal)
├── skeleton_points_ids.tif       # skeleton + nucleoid ID labels
├── calcetin3_20px.tif            # colour-coded section map (20 px sections)
├── kymograph_intensity.png       # intensity kymograph
├── kymograph_varlength.png       # discrete kymograph (variable length)
└── kymograph_fixedlength.png     # discrete kymograph (fixed length = 100%)
```

#### CSV column reference (`tabla_resultados.csv`)

| Column(s) | Description |
|-----------|-------------|
| `id`, `t` | Track ID and frame number |
| `ax`, `ay`, `bx`, `by` | Skeleton endpoint A and B coordinates (1-based, matching MATLAB `find()`) |
| `mx`, `my` | Integer midpoint of the skeleton |
| `mxi`, `myi` | Interpolated sub-pixel midpoint |
| `nx`, `ny` | Nucleoid position (raw MDF values, 0-based) |
| `px`, `py` | Projection of the nucleoid onto the skeleton |
| `dab` | Geodesic length of the skeleton (A→B, quasi-Euclidean) |
| `dpa`, `dpb`, `dpm` | Geodesic distance from A, B, midpoint to the projection |
| `largo_relativo` | Normalised position `dpa / dab` ∈ [0, 1] |
| `cambio_forma`, `cambio_forma2`, `max_dab` | Organelle shape-change descriptors between frames |

---

### CellTrack (2D)

**Required input files:**

| File | Description |
|------|-------------|
| `reference.csv` | 3D trajectories of the container vertices (EVL cells) — columns: `id, t, x, y, z` (µm) |
| `object.csv` | 3D trajectories of the internal objects (deep cells) — same format |

**Steps:**
1. Open Fiji → **Plugins › Tracking › CellTrack**.
2. Load the reference CSV (container vertices).
3. Load the object CSV (internal objects).
4. *(Optional)* Load a preview image.
5. Select an output folder and click **Run**.

**Output:** `posInTime-deepCellsSinDriftSinArrastre.csv` — drift-corrected 3D trajectories for every internal object, in Cartesian coordinates (µm), reconstructed from accumulated angular displacements using the automatically estimated spherical radius.

---

## Algorithm overview

### 1D — Skeleton-based parametrisation

1. **Component selection** — identifies the connected component of the segmentation that contains the tracked nucleoids.
2. **Howe gradient transform** (`HoweSkeleton.java`) — assigns each foreground pixel a centrality score based on the fraction of the object boundary it subtends (perimeter span). Ported line-by-line from the original `skeleton.cpp` MEX.
3. **Morphological thinning** (`MatlabBwmorph.java`) — thresholds the gradient map and thins it to one pixel using the eight look-up tables of MATLAB's `bwmorph('skel', inf)`, including its column-major neighbourhood encoding.
4. **Branch pruning** — multi-source geodesic Dijkstra from all endpoints; iteratively removes branches shorter than a growing threshold until exactly two endpoints remain.
5. **Skeleton extension** — linear extrapolation of each endpoint toward the organelle boundary.
6. **Geodesic projection** — projects each nucleoid to its nearest skeleton pixel and computes quasi-Euclidean distances (diagonal cost = √2) by raster-scan propagation, replicating MATLAB's `bwdistgeodesic`.

### 2D — Barycentric interpolation

1. **Delaunay triangulation** — built over EVL vertex positions at *t* = 0 using exhaustive triplet enumeration with the empty-circumcircle test.
2. **Barycentric coordinates** — computed in 3D via Moore–Penrose pseudoinverse (SVD, Apache Commons Math), replicating MATLAB's `pinv`.
3. **Drift subtraction** — the weighted sum of EVL vertex angular displacements is subtracted from each deep-cell displacement frame by frame.
4. **Cartesian reconstruction** — accumulated angular positions are converted back to (X, Y, Z) using the spherical radius estimated from EVL positions at *t* = 0.

---

## Dependencies

| Library | Version | Purpose |
|---------|---------|---------|
| [ImageJ](https://imagej.net/) | 1.54f | Core image processing API |
| [JTS Topology Suite](https://github.com/locationtech/jts) | 1.19.0 | Geometry primitives |
| [Apache Commons Math](https://commons.apache.org/proper/commons-math/) | 3.6.1 | SVD / pseudoinverse |
| [MiGLayout](https://miglayout.com/) | 5.3 | Swing layout manager |
| [FlatLaf](https://www.formdev.com/flatlaf/) | — | Modern Swing look-and-feel (bundled) |

The plugin is compiled to Java 8 bytecode (class version 52) and runs on any Fiji distribution.

---

## Acknowledgements

Original MATLAB algorithm developed by **Mauricio Cerda** and **Constanza Vásquez** at the [SCIAN Lab](https://scian.cl/), Universidad de Chile. Biological context and validation data provided by **Josefa Macuada** and **Verónica Eisner**.

This plugin was developed as a Computer Science undergraduate thesis at the Universidad de Chile.

---

## License

MIT — see [LICENSE](LICENSE) for details.

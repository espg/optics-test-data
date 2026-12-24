# optics-test-data

Airborne LiDAR point cloud for profiling and benchmarking OPTICS (and other
density-based clustering) implementations. This is the dataset used in the
[OPTICS benchmark post](https://espg.github.io/benchmarking/), re-encoded from
the original 816 MB pandas HDF5 file, which current pandas can no longer open.

![Vegetation returns per square metre](overview.png)

## Files

Attached to the [v1.1 release](https://github.com/espg/optics-test-data/releases/tag/v1.1).
Both are Parquet (zstd) and hold the same 8,338,335 rows in the same order.

| File | Columns | Size |
|---|---|---:|
| `extractionLAS_subset_xyz_v1.1.parquet` | `X`, `Y`, `Z` | 43 MB |
| `extractionLAS_subset_v1.1.parquet` | all 11 | 68 MB |

```
c1982710ae31dd26848ad715bc38dabff937413e07d666b12bc7de0ca4d4bec8  extractionLAS_subset_xyz_v1.1.parquet
a9bd2e675a0e6afe9b6f71ceb95eacc61a4fda8d6d52afe944feb4bbe2af3cac  extractionLAS_subset_v1.1.parquet
```

### Versions

- **v1.1** (use this): removes 166,737 rows that the original file's join to
  the spectrometer imagery had duplicated. See [Duplicates](#duplicates).
- **[v1.0](https://github.com/espg/optics-test-data/releases/tag/v1.0)**:
  row-for-row identical to the original 8,505,072-row file, duplicates
  included. Use it to reproduce the point counts in the benchmark post.

## Loading

```sh
curl -LO https://github.com/espg/optics-test-data/releases/download/v1.1/extractionLAS_subset_xyz_v1.1.parquet
```

```python
import pandas as pd

df = pd.read_parquet("extractionLAS_subset_xyz_v1.1.parquet")  # needs pyarrow
X = df.to_numpy()                                              # (8338335, 3) float64
```

About 200 MB in memory for X/Y/Z, 730 MB for all columns.

## Benchmark subsets

The post times OPTICS and DBSCAN on nested boxes cut from the full cloud.
Counts are for v1.1, with the post's (v1.0) counts alongside:

| Name | Easting (m) | Northing (m) | Points | v1.0 |
|---|---|---|---:|---:|
| 4k | 256450 – 256455 | 4110525 – 4110575 | 4,104 | 4,183 |
| 40k | 256440 – 256460 | 4110500 – 4110600 | 40,815 | 41,624 |
| 400k | 256200 – 256700 | 4110500 – 4110600 | 390,655 | 398,359 |
| 4000k | 256250 – 256650 | 4109500 – 4111000 | 3,900,391 | 3,978,624 |
| all | | | 8,338,335 | 8,505,072 |

```python
def box(df, x0, x1, y0, y1):
    return df[(df.X > x0) & (df.X < x1) & (df.Y > y0) & (df.Y < y1)]

xyz4k = box(df, 256450, 256455, 4110525, 4110575)[["X", "Y", "Z"]].to_numpy()
```

## What the data is

Discrete-return airborne LiDAR over the San Joaquin Experimental Range (SJER),
California, collected by the National Ecological Observatory Network (NEON)
Airborne Observation Platform in June 2013 (Domain 17 campaign). The site is
oak savanna: scattered trees and shrubs over open ground.

- **Extent:** 786 m east–west by 1656 m north–south, UTM zone 11N (WGS84), metres.
- **Filtering:** ground returns are removed. Every point is at least 1.5 m above
  the bare-earth surface, so what remains is vegetation. An ideal clustering
  resolves individual tree and shrub crowns.
- **Sensor:** Optech Gemini, about 1000 m above ground, 100 kHz, ±18.5° scan,
  flight lines 402 m apart with a 669 m swath.
- **Coordinates** are recorded to the centimetre.

### Density

Density is very uneven, which is the point of using it as a benchmark.

- 71% of 1 m cells are empty. Occupied cells hold a median of 20 points
  (5th–95th percentile: 2–49, maximum 186).
- The cloud is essentially one north–south flight line's swath, crossed by an
  east–west calibration strip through the middle and overlapped by a
  neighbouring line on the east side. Where canopy is present, sampling is
  roughly 13–15 points per m² in the north and south thirds and 30–36 in the
  middle band: steps of 2–3×, with no radial falloff.

![Sampling density](density_check.png)

Left: all vegetation returns. Right: returns per m² counted only where canopy
is present, which isolates the flight-line overlap from tree cover.

### Duplicates

The original file was built by joining each LiDAR point to 1 m imagery
pixels. Points lying exactly on a pixel edge (a coordinate ending in .50)
were matched to both neighbouring pixels, and corner points to all four, so
they appear two or four times with the same X, Y and Z but different spectral
and bare-earth values. That affected 2% of rows, spread evenly over the scene.

v1.1 keeps one copy of each, assigning an edge point to the pixel on its east
or north side. Of the 165,124 affected points, 49 could not be matched to a
pixel that way and keep an arbitrary copy.

Genuine coincident returns are kept: 256 points in v1.1 repeat the X, Y and Z of
another point because two laser returns fell within the same centimetre.

### Columns (full file)

| Column | Meaning |
|---|---|
| `X`, `Y` | Easting, northing (m, UTM 11N) |
| `Z` | Elevation (m) |
| `I` | LiDAR return intensity (integer) |
| `R`, `G`, `B`, `NIR` | Imaging-spectrometer bands, sampled from 1 m imagery at the point's location |
| `Be` | Bare-earth elevation under the point (m) |
| `NDVI2015` | Vegetation index (NDVI); named as in the original file |
| `H` | Height above ground, `Z − Be` (m) |

The original file's pandas row index (non-contiguous labels left over from the
larger table this was cut from) is not kept.

## Source and citation

Derived from NEON's 2013 Domain 17 airborne campaign, described in
[NEON Technical Memo 005](https://www.neonscience.org/sites/default/files/biblio-files/TM-005.pdf).
NEON publishes the current version of the point cloud as data product
[DP1.30003.001](https://data.neonscience.org/data-products/DP1.30003.001).
Please cite NEON when using this data.

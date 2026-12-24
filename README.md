# optics-test-data

Airborne LiDAR point cloud for profiling and benchmarking OPTICS (and other
density-based clustering) implementations. This is the dataset used in the
[OPTICS benchmark post](https://espg.github.io/benchmarking/), re-encoded from
the original 816 MB pandas HDF5 file, which current pandas can no longer open.

![Vegetation returns per square metre](overview.png)

## Files

Both files are attached to the [v1.0 release](https://github.com/espg/optics-test-data/releases/tag/v1.0).
They are Parquet (zstd), hold the same 8,505,072 rows in the same order, and
are value-for-value identical to the original file.

| File | Columns | Size | SHA-256 |
|---|---|---:|---|
| `extractionLAS_subset_xyz.parquet` | `X`, `Y`, `Z` | 44 MB | `a10e4b83…186c48` |
| `extractionLAS_subset.parquet` | all 11 | 69 MB | `cad7318c…f1825a5` |

Full checksums:

```
a10e4b831533edae1b3eaee985d0d9b478e6c9196de8a99ce52ee2a46c186c48  extractionLAS_subset_xyz.parquet
cad7318ce7669e450aa04939d3c3c8331233ac90c2723b117a0eddb56f1825a5  extractionLAS_subset.parquet
```

## Loading

```sh
curl -LO https://github.com/espg/optics-test-data/releases/download/v1.0/extractionLAS_subset_xyz.parquet
```

```python
import pandas as pd

df = pd.read_parquet("extractionLAS_subset_xyz.parquet")  # needs pyarrow
X = df.to_numpy()                                         # (8505072, 3) float64
```

About 200 MB in memory for X/Y/Z, 750 MB for all columns.

## Benchmark subsets

The post times OPTICS and DBSCAN on nested boxes cut from the full cloud:

| Name | Easting (m) | Northing (m) | Points |
|---|---|---|---:|
| 4k | 256450 – 256455 | 4110525 – 4110575 | 4,183 |
| 40k | 256440 – 256460 | 4110500 – 4110600 | 41,624 |
| 400k | 256200 – 256700 | 4110500 – 4110600 | 398,359 |
| 4000k | 256250 – 256650 | 4109500 – 4111000 | 3,978,624 |
| all | | | 8,505,072 |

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
  (5th–95th percentile: 2–50, maximum 188).
- The cloud is essentially one north–south flight line's swath, crossed by an
  east–west calibration strip through the middle and overlapped by a
  neighbouring line on the east side. Where canopy is present, sampling is
  roughly 13–15 points per m² in the north and south thirds and 30–36 in the
  middle band: steps of 2–3×, with no radial falloff.
- 166,993 rows (2%) repeat the X, Y and Z of another row. These are not
  repeat laser returns: they are points lying exactly on a 1 m pixel edge
  (a coordinate ending in .50), which the join to the spectrometer imagery
  matched to both neighbouring pixels. They are spread evenly over the scene
  (3.9% of rows everywhere) and make the data a useful test of tie-breaking.

![Sampling density](density_check.png)

Left: all vegetation returns. Right: returns per m² counted only where canopy
is present, which isolates the flight-line overlap from tree cover.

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

# QA/QC & Spatial Metadata Report — Airborne LiDAR Corridor Classification

## 1. Dataset & Coordinate Reference Metadata
- **Project ID:** `01-airborne-lidar-corridor`
- **Source Dataset:** `stadium-utm.laz` (PDAL Airborne LiDAR Benchmark Tile)
- **LAS Format & Attributes:** LAS Version 1.2 | Point Format 3 (`X, Y, Z, Intensity, Return Number, Classification, RGB`)
- **Coordinate Reference System (CRS):** Projected UTM Zone (`Global Shift: -494000.00, -4878000.00, 0.00`)
- **Vertical Relief (`Z` Range):** `126.64 m` (Min) to `181.13 m` (Max) | **Total Relief:** `54.49 m`

## 2. Noise Filtering & Classification Audit Log

| Processing Stage / ASPRS Class | Point Count | % of Cleaned Cloud | Parameters & QA/QC Verification |
| :--- | :---: | :---: | :--- |
| **Raw Input Cloud** | `693,895` | — | Verified LAS header, RGB, Intensity & Return Number integrity |
| **Outlier Noise Removed (`SOR`)** | `13,755` | *(1.98% removed)* | Statistical Outlier Removal (`k = 8`, `nSigma = 2.00`) |
| **Cleaned Working Cloud** | `680,140` | `100.00%` | Zero floating atmospheric/multipath spikes remaining |
| **`ASPRS Class 2` — Bare-Earth Ground** | `404,704` | `59.50%` | Cloth Simulation Filter (`Relief`, `Cloth Res = 1.0m`, `Threshold = 0.5m`) |
| **`ASPRS Class 6` — Stadium & Structures** | `226,664` | `33.33%` | Interactive polygon segmentation + scalar assignment (`SET = 6`) |
| **`ASPRS Class 5` — High Vegetation** | `48,772` | `7.17%` | Canopy segmentation + scalar assignment (`SET = 5`) |

## 3. Visual Cross-Section QA/QC Sign-Off
- **Cross-Section Audit:** Extracted a `20.0 m × 300.0 m` orthogonal elevation profile (`04_cross_section_qaqc.png`) confirming clean separation between the bare-earth playing field (`Class 2`), sloped stadium seating tiers (`Class 6`), and outer tree canopy (`Class 5`) with zero ground-to-structure bleed.

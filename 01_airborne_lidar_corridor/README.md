# Airborne LiDAR Corridor Classification & 3D Cross-Section QA/QC

End-to-end **airborne LiDAR point cloud noise filtering (`SOR`), bare-earth terrain extraction (`CSF`), ASPRS multi-class segmentation (`Class 2`, `Class 5`, `Class 6`), and 3D cross-section elevation QA/QC** executed in **CloudCompare (`EPSG:32615` / UTM Projected)**.

## Engineering Workflow & Quantitative Summary
1. **Raw Telemetry & Global Shift/Scale (`693,895` points):** Loaded projected UTM LiDAR dataset (`stadium-utm.laz`, `54.49 m` vertical relief from `126.64 m` to `181.13 m`) applying Global Shift (`-494000, -4878000, 0`) to preserve millimeter coordinate precision.
2. **Statistical Outlier Removal (`SOR` Filter):** Stripped `13,755` (`1.98%`) floating atmospheric/multipath outliers (`k = 8`, `nSigma = 2.00`), retaining `680,140` clean points.
3. **Bare-Earth Ground Extraction (`CSF` Filter):** Separated `404,704` ground points (`59.50%`) from `275,436` off-ground features (`40.50%`) using Cloth Simulation Filtering (`Relief` scene, `1.0 m` cloth resolution, `0.5 m` threshold).
4. **ASPRS Multi-Class Segmentation & Cross-Section QA/QC:** Segmented `226,664` building/stadium points (`Class 6`, `33.33%`) and `48,772` high-vegetation canopy points (`Class 5`, `7.17%`), merged into a unified `680,140`-point classified `.laz`, and verified vertical separation across a `20.0 m × 300.0 m` 3D cross-section profile.

## Visual Deliverables

### 1. Raw Elevation Relief (`Coord. Z`)
![Raw Corridor Elevation](./03_visual_deliverables/01_raw_corridor_elevation.png)

### 2. CSF Bare-Earth Ground Extraction (`Class 2`)
![CSF Ground Surface](./03_visual_deliverables/02_csf_ground_surface.png)

### 3. Multi-Class ASPRS 3D Classification (`Class 2, 5, 6`)
![Classified 3D Corridor](./03_visual_deliverables/03_classified_3d_corridor.png)

### 4. 3D Cross-Section Elevation Profile QA/QC (`20m × 300m` Slice)
![3D Cross-Section QA/QC](./03_visual_deliverables/04_cross_section_qaqc.png)

## Repository Structure
- `02_processed_outputs/` — Classified 3-class point cloud (`stadium_corridor_classified.laz`)
- `03_visual_deliverables/` — High-resolution 3D elevation, bare-earth, classified, and cross-section QA/QC renders
- `04_qaqc_metadata_report/` — Point-count retention and ASPRS classification audit (`qaqc_metadata_report.md`)

# QA/QC & Spatial Metadata Report — Electrical Utility Grid & RoW Encroachment Analysis

## 1. Project & Coordinate Reference Metadata
- **Project ID:** `05-utility-grid-row-analysis`
- **Study Area:** Rajahmundry 33kV Distribution Corridor (Hospital Road & College Road Feeders)
- **Storage Format:** OGC GeoPackage (`utility_grid_rajahmundry.gpkg`)
- **Coordinate Reference System (CRS):** `EPSG:32644` — WGS 84 / UTM Zone 44N (Metric units for exact buffer & clearance calculations)

## 2. Network Topology & Right-of-Way (RoW) Encroachment Audit

| Layer / Risk Classification | Feature Count | Spatial & QA/QC Verification |
| :--- | :---: | :--- |
| **`substations_and_poles`** (`Point`) | `17` | `1` Substation (`33kV`) + `16` Distribution Poles verified on high-resolution satellite imagery |
| **`power_conductors`** (`LineString`) | `3` | `100%` vertex-snapped (`0.00 m` gap) across `Hospital_Road_33kV`, `Substation_33kV`, and `College_Road_33kV` |
| **`corridor_buildings`** (`Polygon`) | `11` | Orthogonal building footprints digitized along corridor frontage with zero self-intersections |
| **`HIGH RISK (< 15.0 m Primary RoW)`** | `8` *(72.7%)* | `BLDG-01` (`13.48m`), `BLDG-02` (`12.33m`), `BLDG-03` (`8.27m`), `BLDG-05` (`5.83m`), `BLDG-06` (`5.56m`), `BLDG-08` (`10.66m`), `BLDG-09` (`10.88m`), `BLDG-11` (`5.08m`) |
| **`MODERATE RISK (15.0 m – 30.0 m RoW)`** | `2` *(18.2%)* | `BLDG-04` (`28.36m`), `BLDG-07` (`25.07m`) |
| **`CLEAR (> 30.0 m Safe Zone)`** | `1` *(9.1%)* | `BLDG-10` (`34.86m`) |

## 3. Cartographic & Deliverable Sign-Off
- **300-DPI Visual Deliverable:** Exported `01_utility_row_encroachment_map.png` displaying categorized encroachment risk zones, exact meter clearance labels (`dist_to_line_m`), metric scale bar, and legend.

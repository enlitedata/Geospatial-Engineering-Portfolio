# Electrical Utility Grid & Right-of-Way (RoW) Encroachment Analysis

Automated **33kV electrical distribution corridor modeling, vertex-snapped network topology, and multi-zone Right-of-Way (`15m` / `30m`) building clearance analysis** executed in **QGIS 3.40.7 (`EPSG:32644`)**.

## Engineering Workflow & Key Findings
1. **Metric Geodatabase Architecture (`EPSG:32644`):** Built a unified OGC GeoPackage (`utility_grid_rajahmundry.gpkg`) in UTM Zone 44N for exact metric distance and corridor buffer computation.
2. **Snapped Electrical Network Topology:** Extracted `17` substation/pole nodes and `3` continuous 33kV feeders (`power_conductors`) using strict vertex snapping (`0.00 m` topological gaps).
3. **Dual-Zone Right-of-Way (`RoW`) Buffer Modeling:** Generated dissolved `15.0 m` (Primary Danger Zone) and `30.0 m` (Secondary Clearance Corridor) metric buffers along all 33kV feeders.
4. **Automated Spatial Encroachment Classification:** Evaluated `11` corridor structures via spatial `overlay_intersects` and Euclidean `distance()` expressions—flagging **8 High-Risk (`<15m`)**, **2 Moderate-Risk (`15–30m`)**, and **1 Clear (`>30m`)** structures with exact meter clearances (`5.08 m` to `34.86 m`).

## Visual Deliverables

### 1. 33kV Right-of-Way (RoW) Building Encroachment Map (Satellite Basemap)
![33kV Right-of-Way Building Encroachment Map](./03_visual_deliverables/01_utility_row_encroachment_map.png)

### 2. Electrical Network Topology & Dual-Zone Clearance Schematic
![Electrical Network Topology Schematic](./03_visual_deliverables/02_utility_network_schematic.png)

## Repository Structure
- `02_processed_outputs/` — Projected GeoPackage (`utility_grid_rajahmundry.gpkg`) & QGIS workspace (`utility_grid_row_analysis.qgz`)
- `03_visual_deliverables/` — 300-DPI Right-of-Way encroachment map (`01_utility_row_encroachment_map.png`)
- `04_qaqc_metadata_report/` — Quantitative clearance audit and topology verification log (`qaqc_metadata_report.md`)

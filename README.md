# Lagos State Flood Susceptibility Mapping

## Project Overview

A GIS and Python-based project exploring flood susceptibility across Lagos State, Nigeria, using terrain and hydrological data. The project identifies low-lying areas and examines their proximity to rivers, lagoons and other waterways to highlight areas potentially vulnerable to flooding.

## Objectives
- Identify low-lying areas across Lagos State.
- Examine the relationship between elevation, terrain slope and proximity to waterways.
- Explore flood susceptibility patterns across the state's Local Government Areas (LGAs).

## Data Sources
- **Copernicus DEM GLO-30:** 30-metre digital elevation model.
- **OpenStreetMap:** Waterways and hydrological features.
- **geoBoundaries:** Lagos State and LGA administrative boundaries.

## Methodology
- Reprojected spatial datasets to UTM Zone 31N (EPSG:32631).
- Processed and clipped elevation data to the Lagos State boundary.
- Identified low-lying areas at or below 5 metres in elevation.
- Generated 500-metre buffers around waterways to identify nearby land areas.
- Combined elevation, proximity and slope criteria to delineate potential flood-susceptible zones.
- Applied K-Means clustering to group LGAs according to elevation characteristics and lowland coverage.

## Tools and Technologies
Python, QGIS, GeoPandas, Rasterio, NumPy, and Matplotlib.

## Project Output
Flood susceptibility maps and LGA-level summaries highlighting areas with varying degrees of potential flood susceptibility.

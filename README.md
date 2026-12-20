# Network Analysis using QGIS

This repository contains spatial network analysis results developed using QGIS as part of the Spatial Data Analysis coursework.

## Analysis Overview

Two network analysis methods were performed:

### 1. Network Allocation
- Algorithm: GRASS GIS `v.net.alloc`
- Input: Road network and hospital locations.
- Output: Road network allocation based on 27 hospital facilities.
- Result: 36,989 network features.

### 2. Service Area Analysis
- Algorithm: QNEAT3 Iso-Area as Polygons (From Layer).
- Input: Road network and fire station locations.
- Travel speed assumption: 15 km/h.
- Travel time thresholds: 5, 10, and 15 minutes.

## Dataset

The GeoPackage contains spatial input data and analysis outputs, including:
- Road network
- Hospital locations
- Fire station locations
- Network allocation results
- Service area output polygons

## Tools
- QGIS
- GRASS GIS
- QNEAT3
- GeoPackage (.gpkg)

## Repository Structure

```text
Network-Analysis-QGIS/
├── README.md
└── Data/
    └── NetworkAllocation_AnnisaSofiaAlbana.gpkg
```

## Notes

The analysis results represent network-based accessibility under the specified model parameters. Service area estimates use an assumed constant travel speed and do not account for dynamic traffic conditions or actual emergency response times.

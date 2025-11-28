# LInOG IfSAR DEM Mosaicking Workflow

> **A comprehensive guide for stitching, mosaicking, and downsampling IfSAR DEM data using GDAL command-line tools.**

![GDAL](https://img.shields.io/badge/GDAL-3.x-green)
![License](https://img. shields.io/badge/License-MIT-blue)
![Status](https://img. shields.io/badge/Status-Active-brightgreen)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Prerequisites](#prerequisites)
3. [Directory Structure](#directory-structure)
4. [Workflow Phases](#workflow-phases)
5. [Quick Start](#quick-start)
6. [Documentation Pages](#documentation-pages)
7. [Authors](#authors)

---

## Project Overview

### Background

The **LInOG (Land Information on Geohazards)** project requires high-resolution Digital Elevation Model (DEM) data for geospatial analysis. The source data consists of IfSAR (Interferometric Synthetic Aperture Radar) DEM tiles in `. bil` (Band Interleaved by Line) format, organized by Philippine provinces.

### Objectives

| # | Task | Description |
|---|------|-------------|
| 1 | **Provincial Stitching** | Merge individual DEM tiles into provincial mosaics |
| 2 | **CRS Standardization** | Convert all data to WGS84 (EPSG:4326) |
| 3 | **National Mosaic** | Combine all provinces into single seamless DEM |
| 4 | **Downsampling** | Reduce resolution from 5m to 30m for ISCE2 processing |

### Data Specifications

| Property | Source Data | Final Product |
|----------|-------------|---------------|
| **Format** | . bil (Band Interleaved by Line) | GeoTIFF (. tif) |
| **Resolution** | 5 meters | 30 meters |
| **CRS** | PRS 1992 UTM (ESRI:102457) | WGS84 (EPSG:4326) |
| **Coverage** | Provincial tiles | Full study area |
| **NoData Value** | -9999 | -9999 |

### Workflow Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        LInOG DEM PROCESSING                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │  Ilocos Sur │    │  La Union   │    │ Pangasinan  │   ...        │
│  │   . bil      │    │   . bil      │    │   .bil      │             │
│  │   tiles     │    │   tiles     │    │   tiles     │             │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘             │
│         │                  │                  │                     │
│         ▼                  ▼                  ▼                     │
│  ┌─────────────────────────────────────────────────────┐           │
│  │         PHASE 1: Provincial VRT/Merge               │           │
│  │         (gdalbuildvrt / gdal_merge. py)              │           │
│  └─────────────────────────┬───────────────────────────┘           │
│                            │                                        │
│                            ▼                                        │
│  ┌─────────────────────────────────────────────────────┐           │
│  │         PHASE 2: CRS Standardization                │           │
│  │         (gdalwarp → EPSG:4326)                      │           │
│  └─────────────────────────┬───────────────────────────┘           │
│                            │                                        │
│                            ▼                                        │
│  ┌─────────────────────────────────────────────────────┐           │
│  │         PHASE 3: National Mosaic                    │           │
│  │         (gdalbuildvrt + gdal_translate)             │           │
│  └─────────────────────────┬───────────────────────────┘           │
│                            │                                        │
│                            ▼                                        │
│  ┌─────────────────────────────────────────────────────┐           │
│  │         PHASE 4: Downsampling (5m → 30m)            │           │
│  │         (gdalwarp -tr 30 30)                        │           │
│  └─────────────────────────┬───────────────────────────┘           │
│                            │                                        │
│                            ▼                                        │
│  ┌─────────────────────────────────────────────────────┐           │
│  │         FINAL: linog_mosaiced_ifsar_30m.tif         │           │
│  │         (WGS84, 30m resolution, ISCE2-ready)        │           │
│  └─────────────────────────────────────────────────────┘           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

### Software Requirements

**GDAL (Geospatial Data Abstraction Library)** is required for all processing steps. 

```bash
# Check if GDAL is installed and its version
gdalinfo --version
```

**Expected output:**
```
GDAL 3. 4.1, released 2021/12/27
```

### Installing GDAL

<details>
<summary><b>Ubuntu / Debian</b></summary>

```bash
# Update package list
sudo apt-get update

# Install GDAL binaries and Python bindings
sudo apt-get install -y gdal-bin python3-gdal

# Verify installation
gdalinfo --version
```

</details>

<details>
<summary><b>Fedora / CentOS / RHEL</b></summary>

```bash
# Install GDAL
sudo dnf install gdal gdal-python3

# Verify installation
gdalinfo --version
```

</details>

<details>
<summary><b>macOS (Homebrew)</b></summary>

```bash
# Install GDAL via Homebrew
brew install gdal

# Verify installation
gdalinfo --version
```

</details>

<details>
<summary><b>Windows (OSGeo4W)</b></summary>

1. Download OSGeo4W installer from: https://trac. osgeo.org/osgeo4w/
2.  Run installer and select "Express Install"
3. Check "GDAL" package
4. Complete installation
5. Open "OSGeo4W Shell" from Start Menu
6.  Verify: `gdalinfo --version`

</details>

### Required GDAL Tools

| Tool | Purpose | Documentation |
|------|---------|---------------|
| `gdalinfo` | Inspect raster metadata | [Link](https://gdal.org/programs/gdalinfo.html) |
| `gdalbuildvrt` | Create Virtual Raster (VRT) | [Link](https://gdal.org/programs/gdalbuildvrt.html) |
| `gdal_translate` | Convert formats, copy rasters | [Link](https://gdal.org/programs/gdal_translate.html) |
| `gdalwarp` | Reproject, resample, mosaic | [Link](https://gdal. org/programs/gdalwarp.html) |
| `gdal_merge. py` | Merge multiple rasters | [Link](https://gdal.org/programs/gdal_merge.html) |
| `gdal_fillnodata.py` | Fill gaps by interpolation | [Link](https://gdal. org/programs/gdal_fillnodata.html) |
| `gdal_calc.py` | Raster calculator | [Link](https://gdal. org/programs/gdal_calc.html) |
| `gdaldem` | DEM analysis (hillshade, slope) | [Link](https://gdal.org/programs/gdaldem.html) |

---

## Directory Structure

Create this standardized folder structure before processing:

```
/home/user/DEM_Processing/
│
├── raw_data/                    # Original . bil tiles (READ ONLY)
│   ├── ilocos_sur/
│   │   ├── tile_001.bil
│   │   ├── tile_001.hdr
│   │   ├── tile_002.bil
│   │   ├── tile_002.hdr
│   │   └── ...
│   ├── la_union/
│   │   └── ... 
│   ├── pangasinan/
│   │   └── ... 
│   └── [other_provinces]/
│
├── working/                     # Intermediate processing files
│   ├── 01_provincial_vrt/       # VRT files per province
│   ├── 02_provincial_tif/       # GeoTIFF per province (original CRS)
│   ├── 03_provincial_wgs84/     # GeoTIFF per province (WGS84)
│   └── temp/                    # Temporary files
│
├── final/                       # Final output products
│   ├── 5m/                      # Full resolution mosaic
│   └── 30m/                     # Downsampled mosaic
│
├── logs/                        # Processing logs
│
├── scripts/                     # Automation scripts
│
└── docs/                        # Documentation
```

### Setup Commands

```bash
# Create the complete directory structure
# The -p flag creates parent directories if they don't exist

mkdir -p ~/DEM_Processing/{raw_data,working/{01_provincial_vrt,02_provincial_tif,03_provincial_wgs84,temp},final/{5m,30m},logs,scripts,docs}

# Navigate to the working directory
cd ~/DEM_Processing

# Verify structure was created
tree -L 2 ~/DEM_Processing
```

**Explanation:**
- `mkdir -p`: Creates directories recursively (parent directories included)
- `{}`: Brace expansion for creating multiple directories in one command
- `tree -L 2`: Displays directory tree up to 2 levels deep

---

## Workflow Phases

| Phase | Description | Primary Tool | Output |
|-------|-------------|--------------|--------|
| **1** | Data Preparation | `gdalinfo` | Metadata inventory |
| **2** | Provincial Stitching | `gdalbuildvrt` / `gdal_merge.py` | Provincial mosaics |
| **3** | CRS Standardization | `gdalwarp` | WGS84 GeoTIFFs |
| **4** | National Mosaic | `gdalbuildvrt` + `gdal_translate` | Full mosaic (5m) |
| **5** | Downsampling | `gdalwarp` | Final mosaic (30m) |
| **6** | Quality Assurance | `gdalinfo` + `gdaldem` | Statistics + Hillshade |

---

## Quick Start

For experienced users, here's the complete workflow in minimal commands:

```bash
# 1.  Create provincial VRTs
for dir in raw_data/*/; do
    gdalbuildvrt "working/01_provincial_vrt/$(basename $dir). vrt" "$dir"*. bil
done

# 2. Convert to GeoTIFF and reproject to WGS84
for vrt in working/01_provincial_vrt/*.vrt; do
    gdalwarp -t_srs EPSG:4326 -r bilinear -co COMPRESS=LZW "$vrt" \
        "working/03_provincial_wgs84/$(basename $vrt .vrt)_wgs84.tif"
done

# 3. Create national mosaic
gdalbuildvrt final/5m/linog_mosaiced_ifsar_5m.vrt working/03_provincial_wgs84/*.tif
gdal_translate -co COMPRESS=LZW final/5m/linog_mosaiced_ifsar_5m.vrt \
    final/5m/linog_mosaiced_ifsar_5m.tif

# 4.  Downsample to 30m
gdalwarp -tr 30 30 -r bilinear -co COMPRESS=LZW \
    final/5m/linog_mosaiced_ifsar_5m.tif \
    final/30m/linog_mosaiced_ifsar_30m. tif
```

**For detailed explanations of each step, continue to the documentation pages below.**

---

## Documentation Pages

| Page | Description |
|------|-------------|
| [[Phase-1-Data-Preparation]] | Inspect and inventory source data |
| [[Phase-2-Provincial-Stitching]] | Merge tiles per province |
| [[Phase-3-CRS-Standardization]] | Reproject to WGS84 |
| [[Phase-4-National-Mosaic]] | Combine all provinces |
| [[Phase-5-Downsampling]] | Reduce resolution to 30m |
| [[Phase-6-Quality-Assurance]] | Verify final products |
| [[Troubleshooting]] | Common problems and solutions |
| [[Reference-Commands]] | Quick command reference |
| [[Automation-Scripts]] | Batch processing scripts |

---

## Authors

| Role | Name |
|------|------|
| **Processing** | Ariel & Aian |
| **Project Lead** | JD |
| **Project** | LInOG (Land Information on Geohazards) |
| **Date** | November 2025 |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0. 0 | 2025-11-28 | Ariel | Initial documentation |

---

## License

This documentation is part of the LInOG project and is available under the MIT License. 
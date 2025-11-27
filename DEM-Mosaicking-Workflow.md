# LInOG IfSAR DEM Mosaicking Workflow

A comprehensive guide for stitching, mosaicking, and downsampling IfSAR DEM data using GDAL command-line tools. 

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Directory Structure](#directory-structure)
- [Phase 1: Data Preparation](#phase-1-data-preparation)
- [Phase 2: Provincial Tile Stitching](#phase-2-provincial-tile-stitching)
- [Phase 3: CRS Standardization](#phase-3-crs-standardization)
- [Phase 4: Provincial Mosaic Merge](#phase-4-provincial-mosaic-merge)
- [Phase 5: Downsampling](#phase-5-downsampling)
- [Phase 6: Quality Assurance](#phase-6-quality-assurance)
- [Troubleshooting](#troubleshooting)
- [Reference Commands](#reference-commands)

---

## Overview

### Objectives

1.  Stitch DEM tiles per province into GeoTIFF or VRT rasters
2.  Merge all provincial mosaics into one large mosaic (`linog_mosaiced-ifsar. tif`)
3. Downsample from 5-m to 30-m pixel size
4. Ensure final product is in WGS84 (EPSG:4326) for ISCE2 compatibility

### Data Specifications

| Property | Source Data | Final Product |
|----------|-------------|---------------|
| Format | . bil (Band Interleaved by Line) | GeoTIFF (. tif) |
| Resolution | 5 m | 30 m |
| CRS | Various (PRS 1992 UTM) | WGS84 (EPSG:4326) |
| Coverage | Provincial tiles | Full study area |

---

## Prerequisites

### Software Requirements

```bash
# Check GDAL installation
gdalinfo --version

# Expected output: GDAL 3.x.x, released YYYY/MM/DD
```

### Install GDAL (if not installed)

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install gdal-bin python3-gdal

# Fedora/CentOS
sudo dnf install gdal gdal-python3

# macOS (using Homebrew)
brew install gdal
```

### Required GDAL Tools

| Tool | Purpose |
|------|---------|
| `gdalinfo` | Inspect raster metadata |
| `gdalbuildvrt` | Create Virtual Raster (VRT) |
| `gdal_translate` | Convert formats, set nodata |
| `gdalwarp` | Reproject, resample, merge |
| `gdal_merge. py` | Merge multiple rasters |
| `gdal_fillnodata.py` | Fill gaps by interpolation |

---

## Directory Structure

Create this folder structure before starting:

```
/home/user/DEM_Processing/
├── raw_data/
│   ├── ilocos_sur/
│   │   ├── tile_001. bil
│   │   ├── tile_001.hdr
│   │   ├── tile_002.bil
│   │   └── ... 
│   ├── la_union/
│   │   ├── tile_001.bil
│   │   └── ... 
│   ├── pangasinan/
│   └── [other provinces]/
├── working/
│   ├── provincial_vrt/
│   ├── provincial_tif/
│   ├── provincial_wgs84/
│   └── temp/
├── final/
│   ├── 5m/
│   └── 30m/
├── logs/
└── scripts/
```

### Setup Commands

```bash
# Create directory structure
mkdir -p ~/DEM_Processing/{raw_data,working/{provincial_vrt,provincial_tif,provincial_wgs84,temp},final/{5m,30m},logs,scripts}

# Navigate to working directory
cd ~/DEM_Processing
```

---

## Phase 1: Data Preparation

### Step 1. 1: Copy Data from Source

```bash
# Copy data from thumb drive (adjust path as needed)
cp -r /media/usb/IfSAR_Data/* ~/DEM_Processing/raw_data/
```

### Step 1.2: Inventory All Files

```bash
# List all . bil files
find raw_data/ -name "*.bil" | sort > logs/bil_inventory.txt

# Count files per province
for dir in raw_data/*/; do
    count=$(find "$dir" -name "*.bil" | wc -l)
    echo "$(basename $dir): $count files"
done | tee logs/file_counts.txt
```

**Expected Output:**
```
ilocos_sur: 24 files
la_union: 18 files
pangasinan: 32 files
... 
```

### Step 1.3: Inspect Data Properties

```bash
# Check metadata of first file in each province
for dir in raw_data/*/; do
    first_file=$(find "$dir" -name "*.bil" | head -1)
    echo "=== $(basename $dir) ==="
    gdalinfo "$first_file" | grep -E "Size|Coordinate|Pixel|NoData|PROJCRS|EPSG"
    echo ""
done | tee logs/metadata_summary.txt
```

### Step 1.4: Detailed Inspection (Single File)

```bash
# Full metadata for a single file
gdalinfo -stats raw_data/ilocos_sur/tile_001.bil | tee logs/sample_metadata.txt
```

**Key Properties to Note:**

| Property | Example Value | Notes |
|----------|---------------|-------|
| CRS | ESRI:102457 | PRS 1992 UTM Zone 51N |
| Pixel Size | (5. 0, -5.0) | 5-meter resolution |
| NoData Value | -9999 | Or 0, -32768, etc. |
| Data Type | Float32 | Or Int16, etc. |
| Bounds | Xmin, Ymin, Xmax, Ymax | Geographic extent |

---

## Phase 2: Provincial Tile Stitching

### Method A: Using VRT (Recommended - Faster)

VRT (Virtual Raster) is a lightweight XML file that references source tiles without copying data.  This is **faster** and **saves disk space**.

#### Step 2.1: Create VRT for Each Province

```bash
# Navigate to working directory
cd ~/DEM_Processing

# Ilocos Sur
gdalbuildvrt \
    working/provincial_vrt/ilocos_sur. vrt \
    raw_data/ilocos_sur/*. bil

# La Union
gdalbuildvrt \
    working/provincial_vrt/la_union.vrt \
    raw_data/la_union/*.bil

# Pangasinan
gdalbuildvrt \
    working/provincial_vrt/pangasinan.vrt \
    raw_data/pangasinan/*. bil

# [Repeat for other provinces]
```

#### Step 2.2: Batch VRT Creation (All Provinces)

```bash
# Create VRT for all provinces automatically
for province_dir in raw_data/*/; do
    province=$(basename "$province_dir")
    echo "Creating VRT for: $province"
    
    gdalbuildvrt \
        "working/provincial_vrt/${province}.vrt" \
        "${province_dir}"*. bil
    
    echo "✓ Created: working/provincial_vrt/${province}.vrt"
done | tee logs/vrt_creation.log
```

#### Step 2.3: Verify VRT Files

```bash
# Check VRT properties
for vrt in working/provincial_vrt/*.vrt; do
    echo "=== $(basename $vrt) ==="
    gdalinfo "$vrt" | grep -E "Size|Coordinate|Pixel|Driver"
    echo ""
done | tee logs/vrt_verification.log
```

#### Step 2.4: Convert VRT to GeoTIFF (Optional)

If you need actual GeoTIFF files (not just VRT references):

```bash
# Convert single VRT to GeoTIFF
gdal_translate \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    working/provincial_vrt/ilocos_sur.vrt \
    working/provincial_tif/ilocos_sur_5m.tif

# Batch convert all VRTs to GeoTIFF
for vrt in working/provincial_vrt/*.vrt; do
    province=$(basename "$vrt" . vrt)
    echo "Converting: $province"
    
    gdal_translate \
        -of GTiff \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$vrt" \
        "working/provincial_tif/${province}_5m.tif"
    
    echo "✓ Created: working/provincial_tif/${province}_5m.tif"
done | tee logs/tif_conversion.log
```

---

### Method B: Using gdal_merge.py (Alternative)

Use this if you need a single GeoTIFF immediately (skipping VRT). 

#### Step 2.5: Merge Tiles Directly to GeoTIFF

```bash
# Single province merge
gdal_merge.py \
    -o working/provincial_tif/ilocos_sur_5m. tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -n -9999 \
    -a_nodata -9999 \
    raw_data/ilocos_sur/*. bil

# Batch merge all provinces
for province_dir in raw_data/*/; do
    province=$(basename "$province_dir")
    echo "Merging: $province"
    
    gdal_merge.py \
        -o "working/provincial_tif/${province}_5m.tif" \
        -of GTiff \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        -n -9999 \
        -a_nodata -9999 \
        "${province_dir}"*. bil
    
    echo "✓ Created: working/provincial_tif/${province}_5m.tif"
done | tee logs/merge_creation.log
```

---

### VRT vs gdal_merge.py Comparison

| Feature | VRT (gdalbuildvrt) | gdal_merge. py |
|---------|-------------------|---------------|
| **Speed** | ⚡ Very fast (instant) | 🐢 Slower (copies data) |
| **Disk Space** | 💾 Minimal (KB) | 💿 Large (GB) |
| **Data Integrity** | References original tiles | Creates new file |
| **Editing** | Not possible | Can modify pixels |
| **Best For** | Intermediate steps | Final products |
| **Dependency** | Requires source . bil files | Standalone file |

**Recommendation:** Use VRT for intermediate steps, convert to GeoTIFF for final products.

---

## Phase 3: CRS Standardization

### Step 3. 1: Check Current CRS

```bash
# Check CRS of each provincial mosaic
for tif in working/provincial_tif/*.tif; do
    echo "=== $(basename $tif) ==="
    gdalinfo "$tif" | grep -E "PROJCRS|EPSG|ESRI"
done | tee logs/crs_check. log
```

**Common CRS Found:**

| CRS Code | Description |
|----------|-------------|
| ESRI:102457 | PRS 1992 UTM Zone 51N |
| ESRI:102458 | PRS 1992 UTM Zone 52N |
| EPSG:32651 | WGS 84 / UTM Zone 51N |
| EPSG:32652 | WGS 84 / UTM Zone 52N |

### Step 3. 2: Reproject to WGS84 (EPSG:4326)

**Single File:**

```bash
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    working/provincial_tif/ilocos_sur_5m. tif \
    working/provincial_wgs84/ilocos_sur_5m_wgs84.tif
```

**Batch Reproject All Provinces:**

```bash
for tif in working/provincial_tif/*.tif; do
    province=$(basename "$tif" _5m.tif)
    echo "Reprojecting: $province"
    
    gdalwarp \
        -t_srs EPSG:4326 \
        -r bilinear \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$tif" \
        "working/provincial_wgs84/${province}_5m_wgs84.tif"
    
    echo "✓ Created: working/provincial_wgs84/${province}_5m_wgs84.tif"
done | tee logs/reprojection.log
```

### Step 3.3: Verify Reprojection

```bash
# Confirm all files are now in WGS84
for tif in working/provincial_wgs84/*.tif; do
    crs=$(gdalinfo "$tif" | grep -E "EPSG|WGS" | head -1)
    echo "$(basename $tif): $crs"
done | tee logs/crs_verification.log
```

**Expected Output:**
```
ilocos_sur_5m_wgs84.tif: GEOGCRS["WGS 84", ...  EPSG",4326]]
la_union_5m_wgs84. tif: GEOGCRS["WGS 84", ... EPSG",4326]]
... 
```

---

## Phase 4: Provincial Mosaic Merge

### Method A: Using VRT (Recommended)

#### Step 4.1: Create Master VRT

```bash
# Create VRT from all provincial WGS84 files
gdalbuildvrt \
    -resolution highest \
    -r bilinear \
    final/5m/linog_mosaiced_ifsar_5m. vrt \
    working/provincial_wgs84/*.tif
```

#### Step 4.2: Convert Master VRT to GeoTIFF

```bash
gdal_translate \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    final/5m/linog_mosaiced_ifsar_5m.vrt \
    final/5m/linog_mosaiced_ifsar_5m. tif
```

---

### Method B: Using gdal_merge.py

```bash
gdal_merge.py \
    -o final/5m/linog_mosaiced_ifsar_5m.tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -n -9999 \
    -a_nodata -9999 \
    working/provincial_wgs84/*.tif
```

---

### Method C: Using gdalwarp (Best for Gap Handling)

This method handles **overlaps and gaps** better by specifying input priority:

```bash
# Priority merge: First file listed has highest priority
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -srcnodata -9999 \
    -dstnodata -9999 \
    working/provincial_wgs84/ilocos_sur_5m_wgs84. tif \
    working/provincial_wgs84/la_union_5m_wgs84.tif \
    working/provincial_wgs84/pangasinan_5m_wgs84.tif \
    final/5m/linog_mosaiced_ifsar_5m.tif
```

> **Note:** Files are processed in order.  If Province A and Province B overlap, Province A's values are used (because it's listed first).

---

### Handling Gaps Between Provinces

If gaps exist between provinces (one has data, another doesn't):

#### Option 1: Priority Merge with gdalwarp

Put the province WITH data first:

```bash
# Example: Ilocos Sur has data in gap, La Union doesn't
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -srcnodata -9999 \
    -dstnodata -9999 \
    working/provincial_wgs84/ilocos_sur_5m_wgs84. tif \
    working/provincial_wgs84/la_union_5m_wgs84.tif \
    final/5m/linog_mosaiced_ilocos_laUnion_5m.tif
```

#### Option 2: Fill Gaps by Interpolation

After merging, fill remaining nodata areas:

```bash
# Fill gaps with interpolation
gdal_fillnodata.py \
    -md 500 \
    -si 2 \
    -b 1 \
    final/5m/linog_mosaiced_ifsar_5m. tif \
    final/5m/linog_mosaiced_ifsar_5m_filled.tif
```

**Parameters:**

| Flag | Description | Recommended Value |
|------|-------------|-------------------|
| `-md` | Maximum search distance (pixels) | 500-1000 |
| `-si` | Smoothing iterations | 1-3 |
| `-b` | Band number | 1 |

---

## Phase 5: Downsampling

### Step 5.1: Resample from 5m to 30m

```bash
gdalwarp \
    -tr 30 30 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    final/5m/linog_mosaiced_ifsar_5m. tif \
    final/30m/linog_mosaiced_ifsar_30m. tif
```

### Step 5. 2: Alternative Resampling Methods

| Method | Flag | Best For |
|--------|------|----------|
| Nearest Neighbor | `-r near` | Categorical data (not for DEM) |
| Bilinear | `-r bilinear` | DEM (recommended) |
| Cubic | `-r cubic` | Smooth DEM |
| Cubic Spline | `-r cubicspline` | Very smooth DEM |
| Lanczos | `-r lanczos` | High-quality resampling |
| Average | `-r average` | Statistical accuracy |

**For DEM data, use `bilinear` or `cubic`:**

```bash
# Cubic resampling (smoother)
gdalwarp \
    -tr 30 30 \
    -r cubic \
    -co COMPRESS=LZW \
    -co TILED=YES \
    final/5m/linog_mosaiced_ifsar_5m.tif \
    final/30m/linog_mosaiced_ifsar_30m_cubic.tif
```

### Step 5.3: Verify Downsampled File

```bash
gdalinfo final/30m/linog_mosaiced_ifsar_30m. tif | tee logs/final_30m_info.txt
```

**Expected Properties:**

| Property | Expected Value |
|----------|----------------|
| Pixel Size | (30. 0, -30.0) or ~0.00027 degrees |
| CRS | EPSG:4326 (WGS 84) |
| Bands | 1 |
| Data Type | Float32 |

---

## Phase 6: Quality Assurance

### Step 6.1: Generate Statistics

```bash
# Compute statistics for final file
gdalinfo -stats final/30m/linog_mosaiced_ifsar_30m.tif | tee logs/final_statistics.txt
```

### Step 6.2: Create Hillshade for Visual QA

```bash
gdaldem hillshade \
    final/30m/linog_mosaiced_ifsar_30m.tif \
    final/30m/linog_hillshade_30m.tif \
    -z 2 \
    -az 315 \
    -alt 45
```

### Step 6.3: Check for NoData Pixels

```bash
# Count nodata pixels
gdal_calc. py \
    -A final/30m/linog_mosaiced_ifsar_30m.tif \
    --outfile=working/temp/nodata_mask.tif \
    --calc="(A==-9999)*1" \
    --type=Byte \
    --NoDataValue=0

# Get count
gdalinfo -stats working/temp/nodata_mask. tif
```

### Step 6.4: Compare File Sizes

```bash
# Check file sizes
ls -lh final/5m/*. tif final/30m/*.tif | tee logs/file_sizes.txt
```

**Expected Size Reduction:**
- 5m file: ~X GB
- 30m file: ~X/36 GB (should be ~36x smaller)

### Step 6.5: Validate Extent and Coverage

```bash
# Extract extent coordinates
gdalinfo final/30m/linog_mosaiced_ifsar_30m.tif | grep -A 4 "Corner Coordinates"
```

---

## Troubleshooting

### Problem 1: Gap Between Provinces After Merge

**Symptom:** Merged file shows gap between Ilocos Sur and La Union

**Diagnosis:**
```bash
# Check if both files have data in gap area
gdalinfo working/provincial_wgs84/ilocos_sur_5m_wgs84.tif | grep "Upper Left\|Lower Right"
gdalinfo working/provincial_wgs84/la_union_5m_wgs84.tif | grep "Upper Left\|Lower Right"
```

**Solution:** Use gdalwarp with priority order (province with data first):
```bash
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -srcnodata -9999 \
    -dstnodata -9999 \
    working/provincial_wgs84/ilocos_sur_5m_wgs84.tif \
    working/provincial_wgs84/la_union_5m_wgs84.tif \
    final/5m/merged_priority. tif
```

---

### Problem 2: CRS Mismatch Error

**Symptom:** `ERROR: Input files have different projections`

**Solution:** Reproject all to same CRS first:
```bash
for tif in working/provincial_tif/*.tif; do
    gdalwarp -t_srs EPSG:4326 "$tif" "${tif%. tif}_wgs84.tif"
done
```

---

### Problem 3: NoData Values Not Recognized

**Symptom:** Gaps show as 0 or extreme values instead of transparent

**Solution:** Set nodata value explicitly:
```bash
gdal_translate \
    -a_nodata -9999 \
    input.tif \
    output.tif
```

---

### Problem 4: File Too Large / Out of Memory

**Symptom:** Process crashes or runs out of memory

**Solution:** Use VRT and process in chunks:
```bash
# Create VRT first (no memory issue)
gdalbuildvrt output.vrt input1.tif input2.tif

# Convert with BIGTIFF support
gdal_translate \
    -co BIGTIFF=YES \
    -co COMPRESS=LZW \
    output.vrt \
    output.tif
```

---

### Problem 5: Seams Visible at Tile Boundaries

**Symptom:** Sharp lines visible where tiles meet

**Solution:** Apply smoothing filter:
```bash
# Create slightly smoothed version
gdalwarp \
    -r cubicspline \
    -tr 5 5 \
    input.tif \
    output_smoothed.tif
```

---

## Reference Commands

### Quick Reference Table

| Task | Command |
|------|---------|
| Inspect file | `gdalinfo file.tif` |
| Create VRT | `gdalbuildvrt output.vrt input1.bil input2.bil` |
| Convert to GeoTIFF | `gdal_translate -of GTiff input.vrt output.tif` |
| Reproject | `gdalwarp -t_srs EPSG:4326 input.tif output. tif` |
| Merge files | `gdal_merge.py -o output.tif input1.tif input2.tif` |
| Resample | `gdalwarp -tr 30 30 -r bilinear input.tif output. tif` |
| Fill gaps | `gdal_fillnodata. py -md 500 input.tif output. tif` |
| Set nodata | `gdal_translate -a_nodata -9999 input.tif output.tif` |
| Create hillshade | `gdaldem hillshade input.tif hillshade.tif` |

### Useful Flags

| Flag | Purpose | Example |
|------|---------|---------|
| `-co COMPRESS=LZW` | Compress output | Reduces file size |
| `-co TILED=YES` | Create tiled TIFF | Faster access |
| `-co BIGTIFF=YES` | Support files >4GB | Large mosaics |
| `-r bilinear` | Bilinear resampling | DEM interpolation |
| `-t_srs EPSG:4326` | Target CRS | WGS84 |
| `-tr 30 30` | Target resolution | 30m pixels |
| `-srcnodata -9999` | Input nodata value | Gap handling |
| `-dstnodata -9999` | Output nodata value | Gap handling |

---

## Complete Workflow Script

Save as `scripts/process_dem. sh`:

```bash
#!/bin/bash
#
# LInOG DEM Processing Script
# Usage: ./process_dem.sh
#

set -e  # Exit on error

# Configuration
WORK_DIR=~/DEM_Processing
RAW_DIR=$WORK_DIR/raw_data
WORK_VRT=$WORK_DIR/working/provincial_vrt
WORK_TIF=$WORK_DIR/working/provincial_tif
WORK_WGS=$WORK_DIR/working/provincial_wgs84
FINAL_5M=$WORK_DIR/final/5m
FINAL_30M=$WORK_DIR/final/30m
LOG_DIR=$WORK_DIR/logs

# Create directories
mkdir -p $WORK_VRT $WORK_TIF $WORK_WGS $FINAL_5M $FINAL_30M $LOG_DIR

echo "=========================================="
echo "LInOG DEM Processing Pipeline"
echo "Started: $(date)"
echo "=========================================="

# Phase 1: Create provincial VRTs
echo ""
echo "[Phase 1] Creating Provincial VRTs..."
for province_dir in $RAW_DIR/*/; do
    province=$(basename "$province_dir")
    echo "  Processing: $province"
    gdalbuildvrt "$WORK_VRT/${province}. vrt" "${province_dir}"*. bil
done
echo "✓ Phase 1 Complete"

# Phase 2: Convert VRT to GeoTIFF
echo ""
echo "[Phase 2] Converting VRT to GeoTIFF..."
for vrt in $WORK_VRT/*.vrt; do
    province=$(basename "$vrt" .vrt)
    echo "  Converting: $province"
    gdal_translate \
        -of GTiff \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$vrt" \
        "$WORK_TIF/${province}_5m.tif"
done
echo "✓ Phase 2 Complete"

# Phase 3: Reproject to WGS84
echo ""
echo "[Phase 3] Reprojecting to WGS84..."
for tif in $WORK_TIF/*.tif; do
    province=$(basename "$tif" _5m.tif)
    echo "  Reprojecting: $province"
    gdalwarp \
        -t_srs EPSG:4326 \
        -r bilinear \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$tif" \
        "$WORK_WGS/${province}_5m_wgs84.tif"
done
echo "✓ Phase 3 Complete"

# Phase 4: Create Master Mosaic
echo ""
echo "[Phase 4] Creating Master Mosaic..."
gdalbuildvrt \
    -resolution highest \
    "$FINAL_5M/linog_mosaiced_ifsar_5m.vrt" \
    $WORK_WGS/*.tif

gdal_translate \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    "$FINAL_5M/linog_mosaiced_ifsar_5m.vrt" \
    "$FINAL_5M/linog_mosaiced_ifsar_5m. tif"
echo "✓ Phase 4 Complete"

# Phase 5: Downsample to 30m
echo ""
echo "[Phase 5] Downsampling to 30m..."
gdalwarp \
    -tr 30 30 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    "$FINAL_5M/linog_mosaiced_ifsar_5m.tif" \
    "$FINAL_30M/linog_mosaiced_ifsar_30m.tif"
echo "✓ Phase 5 Complete"

# Phase 6: Generate Statistics
echo ""
echo "[Phase 6] Generating Statistics..."
gdalinfo -stats "$FINAL_30M/linog_mosaiced_ifsar_30m.tif" > "$LOG_DIR/final_statistics.txt"
echo "✓ Phase 6 Complete"

echo ""
echo "=========================================="
echo "Processing Complete!"
echo "Finished: $(date)"
echo "=========================================="
echo ""
echo "Final Products:"
echo "  5m:  $FINAL_5M/linog_mosaiced_ifsar_5m.tif"
echo "  30m: $FINAL_30M/linog_mosaiced_ifsar_30m.tif"
echo ""
echo "Log files: $LOG_DIR/"
```

### Make Script Executable

```bash
chmod +x scripts/process_dem. sh
./scripts/process_dem.sh
```

---

## Authors & Acknowledgments

- **Processed by:** Ariel & Aian
- **Project Lead:** JD
- **Project:** LInOG (Land Information on Geohazards)
- **Date:** November 2025

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-27 | Initial workflow documentation |

---

## License

This documentation is part of the LInOG project. 
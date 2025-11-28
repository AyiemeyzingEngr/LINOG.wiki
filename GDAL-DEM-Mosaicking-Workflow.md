
# GDAL DEM Mosaicking - Complete Comprehensive Workflow

Complete step-by-step guide for stitching, mosaicking, and downsampling IfSAR DEM data using GDAL command-line tools with detailed explanations for every command.

**Table of Contents**
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Phase 1: Data Preparation](#phase-1-data-preparation)
- [Phase 2: Provincial Tile Inspection](#phase-2-provincial-tile-inspection)
- [Phase 3: Provincial Stitching with GDAL Merge](#phase-3-provincial-stitching-with-gdal-merge)
- [Phase 4: CRS Standardization](#phase-4-crs-standardization)
- [Phase 5: Full Mosaic Merge](#phase-5-full-mosaic-merge)
- [Phase 6: Downsampling](#phase-6-downsampling)
- [Phase 7: Quality Assurance](#phase-7-quality-assurance)
- [Troubleshooting](#troubleshooting)
- [Complete Automation Scripts](#complete-automation-scripts)
- [Reference Guide](#reference-guide)

---

## Overview

### What We're Doing

This workflow processes raw IfSAR DEM tiles (`. bil` format) into a final analysis-ready mosaic suitable for ISCE2 InSAR processing. 

### Workflow Steps

```
Raw DEM Tiles (. bil)
    ↓
[PHASE 2] Inspect metadata
    ↓
[PHASE 3] Stitch per province using gdal_merge. py
    ↓
Provincial Mosaics (5m resolution)
    ↓
[PHASE 4] Reproject to WGS84
    ↓
WGS84 Provincial Mosaics
    ↓
[PHASE 5] Merge all provinces
    ↓
Full National Mosaic (5m resolution, WGS84)
    ↓
[PHASE 6] Downsample to 30m
    ↓
Final Product (30m resolution, WGS84)
    ↓
[PHASE 7] Quality Assurance & Validation
```

### Data Specifications

| Property | Input Data | Final Output |
|----------|-----------|--------------|
| Format | . bil (Band Interleaved by Line) | GeoTIFF (. tif) |
| Resolution | 5 meters | 30 meters |
| CRS | PRS 1992 UTM (various zones) | WGS84 (EPSG:4326) |
| Coverage | Individual provincial tiles | Single national mosaic |
| Data Type | Float32 / Int16 | Float32 |

---

## Prerequisites

### System Requirements

- Linux/Unix terminal (Ubuntu/Debian recommended)
- At least 50 GB free disk space
- 8GB+ RAM (16GB recommended for large files)
- Fast CPU (processing is CPU-intensive)

### Check GDAL Installation

```bash
# Display GDAL version and installation information
gdalinfo --version
```

**Expected Output:**
```
GDAL 3.x.x, released YYYY/MM/DD
```

**If GDAL is not installed, install it:**

```bash
# Update package manager
sudo apt-get update

# Install GDAL and Python bindings
sudo apt-get install gdal-bin python3-gdal

# Verify installation
gdalinfo --version
gdal_merge. py --help
```

### Required GDAL Tools

| Tool | Purpose | Status |
|------|---------|--------|
| `gdalinfo` | Inspect raster metadata and properties | ✓ Required |
| `gdal_merge. py` | Merge multiple rasters into single output | ✓ Primary Tool |
| `gdalwarp` | Reproject and resample rasters | ✓ Required |
| `gdal_translate` | Convert formats, copy rasters | ✓ Required |
| `gdal_fillnodata.py` | Interpolate across data gaps | ✓ Optional (for gap fixing) |

---

## Setup

### Create Directory Structure

This organized structure keeps files organized and makes processing easier to track. 

```bash
# Navigate to home directory
cd ~

# Create main processing directory
mkdir -p DEM_Processing

# Create subdirectories with clear purposes
mkdir -p DEM_Processing/raw_data
mkdir -p DEM_Processing/raw_data/{ilocos_sur,la_union,pangasinan}
mkdir -p DEM_Processing/working/{provincial_merge,provincial_wgs84,temp}
mkdir -p DEM_Processing/final/{5m,30m}
mkdir -p DEM_Processing/logs
mkdir -p DEM_Processing/scripts
mkdir -p DEM_Processing/qa/{metadata,statistics,visualizations}

# Navigate to working directory
cd ~/DEM_Processing

# Verify structure
tree -L 2  # If tree is installed, shows directory structure
```

**Directory Layout Explanation:**

| Directory | Purpose |
|-----------|---------|
| `raw_data/` | Original . bil files organized by province |
| `working/provincial_merge/` | Merged provincial mosaics (5m, original CRS) |
| `working/provincial_wgs84/` | Reprojected provincial mosaics (5m, WGS84) |
| `final/5m/` | Full mosaic at 5m resolution |
| `final/30m/` | Final product at 30m resolution |
| `logs/` | Processing logs and reports |
| `qa/` | Quality assurance outputs |

### Set Up Environment Variables

These variables make scripts easier to read and modify.

```bash
# Create a configuration file
cat > ~/DEM_Processing/. env_config << 'EOF'
# DEM Processing Configuration
export DEM_ROOT="$HOME/DEM_Processing"
export RAW_DATA="$DEM_ROOT/raw_data"
export WORK_MERGE="$DEM_ROOT/working/provincial_merge"
export WORK_WGS84="$DEM_ROOT/working/provincial_wgs84"
export WORK_TEMP="$DEM_ROOT/working/temp"
export FINAL_5M="$DEM_ROOT/final/5m"
export FINAL_30M="$DEM_ROOT/final/30m"
export LOGS="$DEM_ROOT/logs"
export QA="$DEM_ROOT/qa"

# Processing parameters
export NODATA_VALUE="-9999"
export TARGET_CRS="EPSG:4326"
export RESAMPLING_METHOD="bilinear"
export COMPRESSION="LZW"
EOF

# Load configuration
source ~/DEM_Processing/.env_config
```

**Configuration Explanation:**

- `$DEM_ROOT`: Base directory for all processing
- `$RAW_DATA`: Location of original .bil files
- `$WORK_MERGE`: Intermediate merged files
- `$WORK_WGS84`: Reprojected files
- `$NODATA_VALUE`: Value representing missing data (-9999)
- `$TARGET_CRS`: Target coordinate system (WGS84)
- `$RESAMPLING_METHOD`: How to interpolate pixels during resampling
- `$COMPRESSION`: GeoTIFF compression method (LZW is lossless)

---

## Phase 1: Data Preparation

### Step 1. 1: Copy Data from Source

First, transfer the DEM data from the external drive to your working directory.

```bash
# Mount the external drive (if not already mounted)
# Replace /dev/sdX with your actual device
sudo mount /dev/sdX1 /mnt/usb

# Copy data while preserving directory structure
# The -r flag means recursive (copy directories and contents)
# The -v flag means verbose (show what's being copied)
cp -rv /mnt/usb/IfSAR_Data/* ~/DEM_Processing/raw_data/

# Verify copy completed
echo "Copy complete.  Checking file counts..."
find ~/DEM_Processing/raw_data -name "*.bil" | wc -l
```

**Command Breakdown:**

```bash
cp -rv /source /destination
```

| Flag | Meaning | Purpose |
|------|---------|---------|
| `-r` | Recursive | Copy directories and all contents |
| `-v` | Verbose | Show each file being copied |

**What This Does:**
- Copies all `. bil` and `.hdr` files from thumb drive
- Preserves directory structure (provinces in separate folders)
- Displays each file copied (allows you to monitor progress)

### Step 1. 2: Create File Inventory

Catalog all available DEM tiles to understand data volume and organization.

```bash
# Find all .bil files and list them
find ~/DEM_Processing/raw_data -name "*.bil" -type f | sort > ~/DEM_Processing/logs/bil_inventory.txt

# Display the inventory
cat ~/DEM_Processing/logs/bil_inventory.txt
```

**Expected Output Example:**
```
/home/user/DEM_Processing/raw_data/ilocos_sur/tile_001.bil
/home/user/DEM_Processing/raw_data/ilocos_sur/tile_002.bil
/home/user/DEM_Processing/raw_data/ilocos_sur/tile_003.bil
/home/user/DEM_Processing/raw_data/la_union/tile_001.bil
... 
```

### Step 1. 3: Count Files Per Province

Determine how many tiles belong to each province.

```bash
# Create a summary of file counts per province
echo "DEM Tile Inventory by Province" > ~/DEM_Processing/logs/province_file_counts.txt
echo "================================" >> ~/DEM_Processing/logs/province_file_counts. txt
echo "" >> ~/DEM_Processing/logs/province_file_counts.txt

# Loop through each province directory
for province_dir in ~/DEM_Processing/raw_data/*/; do
    # Extract province name from directory path
    province=$(basename "$province_dir")
    
    # Count . bil files in this province
    count=$(find "$province_dir" -name "*.bil" -type f | wc -l)
    
    # Print result
    echo "$province: $count files"
    echo "$province: $count files" >> ~/DEM_Processing/logs/province_file_counts. txt
done

# Display results
cat ~/DEM_Processing/logs/province_file_counts.txt
```

**Command Breakdown:**

```bash
for province_dir in ~/DEM_Processing/raw_data/*/; do
    province=$(basename "$province_dir")
    count=$(find "$province_dir" -name "*.bil" | wc -l)
    echo "$province: $count files"
done
```

| Component | Explanation |
|-----------|-------------|
| `for ...  in ...  do` | Loop through each directory |
| `basename "$province_dir"` | Extract directory name (province name) |
| `find ...  -name "*.bil"` | Find all .bil files |
| `wc -l` | Count number of lines (files) |

**Expected Output:**
```
ilocos_sur: 24 files
la_union: 18 files
pangasinan: 32 files
benguet: 15 files
```

---

## Phase 2: Provincial Tile Inspection

Understanding your data's properties is critical before processing.

### Step 2. 1: Inspect First File Metadata

Check the metadata of one file from each province to understand CRS and properties.

```bash
# Get first . bil file from Ilocos Sur
first_file=$(find ~/DEM_Processing/raw_data/ilocos_sur -name "*. bil" | head -1)

# Display full metadata
gdalinfo "$first_file"
```

**Command Explanation:**

```bash
gdalinfo file.bil
```

This command displays complete metadata including:
- Driver (format information)
- Size and resolution
- Coordinate Reference System (CRS)
- NoData value
- Band information
- Geographic extent

**Key Information to Note:**

Look for these lines in output:

```
Driver: EHdr/ESRI . hdr Labelled
Size is 2048, 2048
Coordinate System is:
PROJCRS["PRS92 / UTM zone 51N",
  ... 
  AUTHORITY["EPSG","102457"]]
Pixel Size = (5.000000,-5.000000)
NoData Value=-9999
```

| Property | Your Value | Notes |
|----------|-----------|-------|
| Driver | ESRI .hdr | Format of . bil/. hdr files |
| Size | 2048 x 2048 | Tile dimensions in pixels |
| CRS | EPSG:102457 | Current projection (PRS 1992 UTM Zone 51N) |
| Pixel Size | 5 m | Resolution: 5 meters |
| NoData | -9999 | Missing data value |

### Step 2.2: Compare CRS Across Provinces

Verify if all provinces use the same coordinate system.

```bash
# Create a summary of CRS for all provinces
echo "CRS Summary for All Provinces" > ~/DEM_Processing/logs/crs_summary.txt
echo "=============================" >> ~/DEM_Processing/logs/crs_summary. txt
echo "" >> ~/DEM_Processing/logs/crs_summary.txt

# Loop through each province
for province_dir in ~/DEM_Processing/raw_data/*/; do
    province=$(basename "$province_dir")
    
    # Get first file from province
    first_file=$(find "$province_dir" -name "*. bil" | head -1)
    
    # Extract CRS information
    echo "Province: $province" >> ~/DEM_Processing/logs/crs_summary.txt
    echo "File: $(basename $first_file)" >> ~/DEM_Processing/logs/crs_summary.txt
    
    # Use gdalinfo to get CRS, then filter for relevant lines
    gdalinfo "$first_file" | grep -E "PROJCRS|EPSG|AUTHORITY" >> ~/DEM_Processing/logs/crs_summary.txt
    
    echo "" >> ~/DEM_Processing/logs/crs_summary.txt
done

# Display results
cat ~/DEM_Processing/logs/crs_summary.txt
```

**Command Breakdown:**

```bash
gdalinfo "$first_file" | grep -E "PROJCRS|EPSG|AUTHORITY"
```

| Component | Purpose |
|-----------|---------|
| `gdalinfo` | Get all metadata |
| `\|` (pipe) | Send output to next command |
| `grep -E` | Filter lines matching patterns |
| `PROJCRS\|EPSG\|AUTHORITY` | Search for CRS-related info |

### Step 2.3: Check Pixel Size and NoData Values

Ensure consistency across all tiles.

```bash
# Check pixel size and nodata for all tiles
echo "Pixel Size and NoData Summary" > ~/DEM_Processing/logs/pixel_nodata_summary.txt
echo "=============================" >> ~/DEM_Processing/logs/pixel_nodata_summary.txt
echo "" >> ~/DEM_Processing/logs/pixel_nodata_summary.txt

# Process each province
for province_dir in ~/DEM_Processing/raw_data/*/; do
    province=$(basename "$province_dir")
    echo "Province: $province" >> ~/DEM_Processing/logs/pixel_nodata_summary.txt
    
    # Check first 3 files from this province
    find "$province_dir" -name "*.bil" | head -3 | while read file; do
        echo "  File: $(basename $file)" >> ~/DEM_Processing/logs/pixel_nodata_summary.txt
        
        # Extract pixel size and nodata
        gdalinfo "$file" | grep -E "Pixel Size|NoData" >> ~/DEM_Processing/logs/pixel_nodata_summary. txt
    done
    
    echo "" >> ~/DEM_Processing/logs/pixel_nodata_summary.txt
done

# Display results
cat ~/DEM_Processing/logs/pixel_nodata_summary.txt
```

**Critical Checks:**

```
ALL tiles should have:
✓ Same pixel size (5. 0 x 5.0 meters)
✓ Same CRS (all EPSG:102457 or similar)
✓ Same NoData value (-9999 or consistent value)
✓ . hdr header files accompanying .bil files
```

**If inconsistencies found:**
- Document them in logs
- May need to standardize before merging
- See Phase 4 for CRS standardization

### Step 2.4: Detailed Single File Inspection

Get complete statistics for one representative file. 

```bash
# Full inspection of first file with statistics
first_file=$(find ~/DEM_Processing/raw_data/ilocos_sur -name "*.bil" | head -1)

# Save complete inspection to file
gdalinfo -stats "$first_file" > ~/DEM_Processing/logs/detailed_file_inspection.txt

# Display on screen
cat ~/DEM_Processing/logs/detailed_file_inspection.txt
```

**Key Statistics to Review:**

```
Band 1 Block=2048x2 Type=Float32 ColorInterp=Gray
  Min=-9999. 000 Max=2456.123 Mean=856.432 StdDev=342.156
```

| Statistic | Interpretation |
|-----------|----------------|
| Min | Lowest elevation value (may be -9999 for NoData) |
| Max | Highest elevation value |
| Mean | Average elevation |
| StdDev | Variation in elevations (should be > 0) |

---

## Phase 3: Provincial Stitching with GDAL Merge

Now we merge individual tiles within each province into single rasters.

### Understanding gdal_merge. py

Before running commands, understand what gdal_merge. py does:

```
Input:  tile_1.bil, tile_2.bil, tile_3.bil, ...
          ↓         ↓         ↓
        [Merge all tiles together]
          ↓
Output: province_merged.tif (single file)
```

**Key Features:**

| Feature | Description |
|---------|-------------|
| **Overlap Handling** | First file listed takes priority in overlaps |
| **NoData Handling** | Preserves nodata values; doesn't overwrite with zero |
| **Compression** | Can compress output to save space |
| **Tiling** | Creates internal tiles for faster access |

### Step 3.1: Basic Merge for Single Province

Start with one province to test the workflow.

```bash
# Create output directory if not exists
mkdir -p ~/DEM_Processing/working/provincial_merge

# Merge all tiles from Ilocos Sur province
gdal_merge.py \
    -o ~/DEM_Processing/working/provincial_merge/ilocos_sur_5m.tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -n -9999 \
    -a_nodata -9999 \
    ~/DEM_Processing/raw_data/ilocos_sur/*. bil
```

**Command Breakdown - Line by Line:**

```bash
gdal_merge.py                          # Tool: merge multiple rasters
    -o output_file                      # -o: Output file path
    -of GTiff                           # -of: Output format (GeoTIFF)
    -co COMPRESS=LZW                    # -co: Creation option - compress
    -co TILED=YES                       # -co: Create internal tiles
    -co BIGTIFF=YES                     # -co: Support files > 4GB
    -n -9999                            # -n: Input nodata value
    -a_nodata -9999                     # -a_nodata: Set output nodata
    input_files                         # Input . bil files (wildcards OK)
```

**Parameter Explanations:**

| Parameter | Purpose | Why We Use It |
|-----------|---------|---------------|
| `-o` | Output filename | Specifies where to save result |
| `-of GTiff` | Output format | GeoTIFF is standard for GIS data |
| `-co COMPRESS=LZW` | Compression | LZW reduces file size without losing data |
| `-co TILED=YES` | Internal tiling | Speeds up data access and processing |
| `-co BIGTIFF=YES` | BigTIFF format | Allows files > 4 GB (DEMs are large) |
| `-n -9999` | Input nodata | Tells GDAL what value represents missing data |
| `-a_nodata -9999` | Output nodata | Set same value in output |
| `*. bil` | Input files | Wildcard = all . bil files in directory |

**Expected Output:**

```
0... 10... 20...30...40...50... 60...70...80...90... 100 - done. 
```

Progress indicator shows completion percentage.  This may take 5-15 minutes depending on file sizes.

### Step 3.2: Verify Merge Completed Successfully

Check the output file was created and is valid.

```bash
# Check file was created and get its size
ls -lh ~/DEM_Processing/working/provincial_merge/ilocos_sur_5m.tif

# Inspect the merged file
gdalinfo ~/DEM_Processing/working/provincial_merge/ilocos_sur_5m.tif | head -30
```

**Look for in gdalinfo output:**

```
Driver: GTiff/GeoTIFF
Size is 8192, 8192                    # Should be larger than single tile
Coordinate System is: ... EPSG:102457  # Should match original
Pixel Size = (5.000000,-5.000000)    # Should be 5 meters
```

**File size should be roughly:**
```
Single tile: ~32 MB (2048 × 2048 pixels)
Merged (4 tiles): ~128 MB
```

### Step 3.3: Batch Merge All Provinces

Now merge all remaining provinces using a loop.

```bash
# Create output directory
mkdir -p ~/DEM_Processing/working/provincial_merge

# Loop through each province directory
for province_dir in ~/DEM_Processing/raw_data/*/; do
    # Extract province name from directory path
    province=$(basename "$province_dir")
    
    # Skip if already processed (optional)
    if [ -f "~/DEM_Processing/working/provincial_merge/${province}_5m.tif" ]; then
        echo "Skipping $province (already processed)"
        continue
    fi
    
    # Print status message
    echo "Merging: $province"
    echo "  Input: $(find "$province_dir" -name "*.bil" | wc -l) files"
    echo "  Starting at: $(date)"
    
    # Run gdal_merge.py for this province
    gdal_merge.py \
        -o "~/DEM_Processing/working/provincial_merge/${province}_5m.tif" \
        -of GTiff \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        -n -9999 \
        -a_nodata -9999 \
        "${province_dir}"*. bil
    
    # Print completion message
    echo "  ✓ Complete: $(date)"
    echo ""
done | tee ~/DEM_Processing/logs/batch_merge. log
```

**Loop Breakdown:**

```bash
for province_dir in ~/DEM_Processing/raw_data/*/; do
```
- Loops through each province subdirectory
- `*/` means "all directories"

```bash
province=$(basename "$province_dir")
```
- Extracts directory name (e.g., "ilocos_sur" from path)

```bash
if [ -f "file_path" ]; then
    continue
fi
```
- Checks if file already exists
- `continue` skips to next province if so

```bash
"${province_dir}"*.bil
```
- Expands to all .bil files in that province
- Quotes prevent filename splitting

**Command saves output to log:**
```bash
| tee ~/DEM_Processing/logs/batch_merge.log
```
- `tee` writes to file AND screen simultaneously

### Step 3.4: Verify All Provincial Merges

Check all provinces merged successfully.

```bash
# Summary of merged files
echo "Provincial Merge Summary" > ~/DEM_Processing/logs/merge_verification.txt
echo "=======================" >> ~/DEM_Processing/logs/merge_verification.txt
echo "" >> ~/DEM_Processing/logs/merge_verification.txt

# Check each merged file
for merged_tif in ~/DEM_Processing/working/provincial_merge/*.tif; do
    province=$(basename "$merged_tif" _5m.tif)
    size=$(ls -lh "$merged_tif" | awk '{print $5}')
    
    # Get dimensions and CRS
    info=$(gdalinfo "$merged_tif" | grep -E "Size|EPSG")
    
    echo "Province: $province" >> ~/DEM_Processing/logs/merge_verification.txt
    echo "  File Size: $size" >> ~/DEM_Processing/logs/merge_verification.txt
    echo "  Info: $info" >> ~/DEM_Processing/logs/merge_verification.txt
    echo "" >> ~/DEM_Processing/logs/merge_verification.txt
done

# Display verification
cat ~/DEM_Processing/logs/merge_verification.txt

# List all merged files
echo ""
echo "All Merged Files:"
ls -lh ~/DEM_Processing/working/provincial_merge/
```

**Expected Results:**

```
Provincial Merge Summary
=======================

Province: ilocos_sur
  File Size: 847M
  Info: Size is 8192, 8192
  Info: EPSG",102457"

Province: la_union
  File Size: 612M
  Info: Size is 6144, 6144
  Info: EPSG",102457"
```

---

## Phase 4: CRS Standardization

Convert all provincial mosaics from PRS 1992 UTM to WGS84 (EPSG:4326). 

### Understanding CRS Conversion

```
PRS 1992 UTM Zone 51N (ESRI:102457)
    ↓
  [gdalwarp with -t_srs EPSG:4326]
    ↓
WGS84 (EPSG:4326)
```

**Why we do this:**
- WGS84 is international standard
- ISCE2 expects WGS84
- Allows merging of tiles from different UTM zones
- Standard for geospatial data sharing

### Step 4.1: Reproject Single Province

Test reprojection on one file first.

```bash
# Create output directory
mkdir -p ~/DEM_Processing/working/provincial_wgs84

# Reproject Ilocos Sur to WGS84
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    ~/DEM_Processing/working/provincial_merge/ilocos_sur_5m.tif \
    ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif
```

**Command Breakdown:**

```bash
gdalwarp                          # Tool: warp (reproject/resample)
    -t_srs EPSG:4326              # -t_srs: Target CRS
    -r bilinear                   # -r: Resampling method
    -co COMPRESS=LZW              # Creation option: compression
    -co TILED=YES                 # Creation option: tiling
    -co BIGTIFF=YES               # Creation option: BigTIFF support
    input_file                    # Input file (UTM)
    output_file                   # Output file (WGS84)
```

**Parameter Explanations:**

| Parameter | Purpose | Why We Use It |
|-----------|---------|---------------|
| `-t_srs EPSG:4326` | Target CRS | Reproject to WGS84 (lat/lon) |
| `-r bilinear` | Resampling method | Bilinear = good for continuous data like DEMs |
| `-co COMPRESS=LZW` | Compression | Reduce file size |
| `-co TILED=YES` | Tiling | Improves performance |
| `-co BIGTIFF=YES` | BigTIFF format | Support large files |

**Resampling Methods for DEM:**

| Method | Speed | Quality | Best For |
|--------|-------|---------|----------|
| `nearest` | ⚡ Very Fast | ⭐ Low | Categorical data only |
| `bilinear` | ⚡ Fast | ⭐⭐⭐ Good | DEM data (recommended) |
| `cubic` | 🐌 Medium | ⭐⭐⭐⭐ Better | Smooth DEM |
| `cubicspline` | 🐢 Slow | ⭐⭐⭐⭐ Best | Very smooth DEM |

**We use `bilinear` because:**
- Good balance of speed and quality
- Doesn't create artifacts
- Standard for DEM processing
- Sufficient for 5m resolution

**Expected Output:**

```
Creating output file that is 13107W x 17793H. 
Processing ...  0... 10...20...30...40...50...60...70...80...90...100 - done. 
```

This shows progress and may take 10-30 minutes depending on file size.

### Step 4. 2: Verify Reprojection

Check the output is in WGS84 and looks correct.

```bash
# Check CRS of reprojected file
gdalinfo ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif | grep -E "GEOGCRS|EPSG|Size|Pixel"
```

**Look for in output:**

```
GEOGCRS["WGS 84",... EPSG",4326"]]    ✓ Correct CRS
Size is 13107, 17793                  ✓ Size may change slightly
Pixel Size = (0.000045,0.000045)     ✓ Now in degrees instead of meters
```

**File size should be similar to input** (compression same)

### Step 4.3: Batch Reproject All Provinces

Process all provinces automatically.

```bash
# Create output directory
mkdir -p ~/DEM_Processing/working/provincial_wgs84

# Loop through each merged provincial file
for merged_tif in ~/DEM_Processing/working/provincial_merge/*.tif; do
    # Extract province name
    province=$(basename "$merged_tif" _5m.tif)
    
    echo "Reprojecting: $province"
    echo "  Input:  $(basename $merged_tif)"
    echo "  Output: ${province}_5m_wgs84.tif"
    echo "  Started: $(date)"
    
    # Reproject to WGS84
    gdalwarp \
        -t_srs EPSG:4326 \
        -r bilinear \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$merged_tif" \
        "~/DEM_Processing/working/provincial_wgs84/${province}_5m_wgs84.tif"
    
    echo "  ✓ Complete: $(date)"
    echo ""
    
done | tee ~/DEM_Processing/logs/reprojection. log
```

**Loop Explanation:**

```bash
for merged_tif in ~/DEM_Processing/working/provincial_merge/*.tif; do
```
- Loops through all . tif files in provincial_merge directory

```bash
province=$(basename "$merged_tif" _5m.tif)
```
- Removes path and "_5m.tif" suffix to get province name
- Example: "ilocos_sur_5m.tif" → "ilocos_sur"

### Step 4.4: Verify All Reprojections

Confirm all files are now in WGS84. 

```bash
# Check all reprojected files
echo "CRS Verification - All Reprojected Files" > ~/DEM_Processing/logs/crs_verification_final.txt
echo "========================================" >> ~/DEM_Processing/logs/crs_verification_final. txt
echo "" >> ~/DEM_Processing/logs/crs_verification_final.txt

for wgs84_tif in ~/DEM_Processing/working/provincial_wgs84/*. tif; do
    echo "File: $(basename $wgs84_tif)" >> ~/DEM_Processing/logs/crs_verification_final. txt
    
    # Extract CRS info
    gdalinfo "$wgs84_tif" | grep -A 1 "GEOGCRS" >> ~/DEM_Processing/logs/crs_verification_final.txt
    
    # Extract pixel size (should be in degrees)
    gdalinfo "$wgs84_tif" | grep "Pixel Size" >> ~/DEM_Processing/logs/crs_verification_final.txt
    
    echo "" >> ~/DEM_Processing/logs/crs_verification_final.txt
done

# Display results
cat ~/DEM_Processing/logs/crs_verification_final.txt
```

**Success Criteria:**

```
✓ All files show "GEOGCRS["WGS 84"..."EPSG",4326"]]"
✓ All files show Pixel Size in degrees (~0.000045 degrees)
✓ No files show UTM (should NOT see "PROJCS" or "UTM")
```

---

## Phase 5: Full Mosaic Merge

Merge all provincial mosaics (now in WGS84) into one national mosaic.

### Step 5.1: Merge All Provinces Using gdal_merge. py

Combine all provincial mosaics into single file.

```bash
# Create output directory
mkdir -p ~/DEM_Processing/final/5m

# Merge all WGS84 provincial files
gdal_merge.py \
    -o ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -n -9999 \
    -a_nodata -9999 \
    ~/DEM_Processing/working/provincial_wgs84/*.tif
```

**This command is identical to provincial merge, but:**

| Aspect | Provincial Merge | National Merge |
|--------|-----------------|----------------|
| **Input** | Individual . bil tiles | Provincial .tif mosaics |
| **Number of files** | 10-40 per province | 4-5 provinces |
| **Output size** | ~500 MB - 1 GB | ~3-5 GB |
| **Processing time** | 5-15 minutes | 10-30 minutes |
| **Output extent** | One province | Entire study area |

**Expected Output:**

```
0...10...20...30...40...50...60...70...80...90...100 - done. 
```

### Step 5. 2: Verify National Mosaic

Check the merged national mosaic.

```bash
# Inspect the national mosaic
gdalinfo ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif | head -40

# Get file size
ls -lh ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif

# Get statistics
gdalinfo -stats ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif | grep -A 5 "Band 1"
```

**Look for in output:**

```
Driver: GTiff/GeoTIFF
Size is [large numbers]              # Combined extent of all provinces
GEOGCRS["WGS 84",...EPSG",4326"]]   ✓ WGS84 CRS
Pixel Size = (0.000045, -0.000045)   ✓ Degrees (5 meters)
Band 1 Block=512x512 Type=Float32
  Min=XXX Max=XXX Mean=XXX StdDev=XXX  ✓ Statistics computed
```

### Step 5. 3: Handling Gaps Between Provinces

If gaps exist between provinces (one has data, another doesn't), use priority-based merge:

```bash
# Alternative: Use gdalwarp for priority-based merge
# List provinces with data first (highest priority)

gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -srcnodata -9999 \
    -dstnodata -9999 \
    ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif \
    ~/DEM_Processing/working/provincial_wgs84/la_union_5m_wgs84. tif \
    ~/DEM_Processing/working/provincial_wgs84/pangasinan_5m_wgs84. tif \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_priority.tif
```

**Why this matters:**

- `gdalwarp` processes files in order
- First file listed has priority in overlaps
- If Province A has data in overlap, list it first
- Useful when one province has gaps

**Difference: gdal_merge.py vs gdalwarp**

| Feature | gdal_merge.py | gdalwarp |
|---------|---------------|----------|
| **Speed** | ⚡ Faster | 🐌 Slower |
| **Quality** | ✓ Good | ✓ Excellent |
| **Priority control** | Limited | ✓ Full control |
| **Resampling** | Basic | ✓ Full resampling options |
| **Memory usage** | Lower | Higher |

---

## Phase 6: Downsampling

Reduce resolution from 5 meters to 30 meters using `gdalwarp`.

### Understanding Downsampling

```
5m resolution: 1 pixel = 25 square meters
    ↓
[Downsample by factor of 6]
    ↓
30m resolution: 1 pixel = 900 square meters
(36x fewer pixels total)
```

**Benefits of 30m:**
- ✓ File size ~36x smaller
- ✓ Faster processing
- ✓ Standard for regional analysis
- ✓ Compatible with SRTM data
- ✓ Sufficient for many applications

### Step 6.1: Downsample to 30 Meters

Reduce resolution from 5m to 30m.

```bash
# Create output directory
mkdir -p ~/DEM_Processing/final/30m

# Resample from 5m to 30m resolution
gdalwarp \
    -tr 30 30 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif
```

**Command Breakdown:**

```bash
gdalwarp                               # Tool: warp/resample
    -tr 30 30                          # -tr: Target resolution 30x30
    -r bilinear                        # -r: Use bilinear resampling
    -co COMPRESS=LZW                   # Creation option: compression
    -co TILED=YES                      # Creation option: tiling
    -co BIGTIFF=YES                    # Creation option: BigTIFF
    input_5m.tif                       # Input file (5m resolution)
    output_30m.tif                     # Output file (30m resolution)
```

**Parameter Explanations:**

| Parameter | Purpose | Why |
|-----------|---------|-----|
| `-tr 30 30` | Target resolution | Downsample to 30 × 30 meters |
| `-r bilinear` | Resampling method | Smooth interpolation for DEM |
| `-co COMPRESS=LZW` | Lossless compression | Reduce file size without data loss |
| `-co TILED=YES` | Create internal tiles | Improve read performance |
| `-co BIGTIFF=YES` | Support large files | Handle multi-GB files |

**Expected Output:**

```
Creating output file that is 6554W x 8897H. 
Processing ...  0...10...20...10...20...30...40...50...60...70...80...90...100 - done. 
```

Processing time typically 10-30 minutes. 

### Step 6.2: Compare File Sizes

Verify downsampling reduced file size appropriately.

```bash
# Compare 5m and 30m files
echo "File Size Comparison" > ~/DEM_Processing/logs/file_size_comparison.txt
echo "====================" >> ~/DEM_Processing/logs/file_size_comparison.txt
echo "" >> ~/DEM_Processing/logs/file_size_comparison.txt

# 5m file
file_5m=~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif
size_5m=$(ls -lh "$file_5m" | awk '{print $5}')
size_5m_bytes=$(ls -l "$file_5m" | awk '{print $5}')

echo "5m Resolution:" >> ~/DEM_Processing/logs/file_size_comparison.txt
echo "  File: $(basename $file_5m)" >> ~/DEM_Processing/logs/file_size_comparison.txt
echo "  Size: $size_5m" >> ~/DEM_Processing/logs/file_size_comparison.txt

# 30m file
file_30m=~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif
size_30m=$(ls -lh "$file_30m" | awk '{print $5}')
size_30m_bytes=$(ls -l "$file_30m" | awk '{print $5}')

echo "" >> ~/DEM_Processing/logs/file_size_comparison.txt
echo "30m Resolution:" >> ~/DEM_Processing/logs/file_size_comparison.txt
echo "  File: $(basename $file_30m)" >> ~/DEM_Processing/logs/file_size_comparison.txt
echo "  Size: $size_30m" >> ~/DEM_Processing/logs/file_size_comparison. txt

# Calculate ratio
if [ "$size_5m_bytes" -gt 0 ]; then
    ratio=$(echo "scale=2; $size_5m_bytes / $size_30m_bytes" | bc)
    echo "" >> ~/DEM_Processing/logs/file_size_comparison.txt
    echo "Reduction Factor: ${ratio}x smaller" >> ~/DEM_Processing/logs/file_size_comparison. txt
fi

# Display
cat ~/DEM_Processing/logs/file_size_comparison.txt
```

**Expected Results:**

```
5m Resolution:
  File: linog_mosaiced_ifsar_5m_wgs84. tif
  Size: 4.2 GB

30m Resolution:
  File: linog_mosaiced_ifsar_30m_wgs84.tif
  Size: 116 MB

Reduction Factor: 36. 21x smaller
```

**Theoretical reduction:** 36x (6² reduction in linear dimension = 36x in area)
**Expected actual:** 30-40x (varies based on data compression)

### Step 6.3: Verify 30m Resolution

Confirm output is actually 30m resolution.

```bash
# Check pixel size of 30m file
gdalinfo ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif | grep -E "Size|Pixel Size|CRS|EPSG"
```

**Expected output:**

```
Size is 6554, 8897                          # Dimensions in pixels
Pixel Size = (0.00026958,-0.00026958)      # In degrees (≈ 30 meters at equator)
GEOGCRS["WGS 84",... EPSG",4326"]]         # Confirm WGS84
```

**Pixel size in degrees ≈ 30 meters at equator:**
- 1 degree latitude ≈ 111 km
- 30 m ÷ 111 km = 0.00027 degrees
- At 16°N latitude: ~0.00029 degrees (actual value varies with latitude)

---

## Phase 7: Quality Assurance

Comprehensive validation of final product.

### Step 7.1: Generate Statistics

Compute and review data statistics.

```bash
# Compute statistics and save to file
gdalinfo -stats ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif > ~/DEM_Processing/qa/statistics_30m.txt

# Display statistics
cat ~/DEM_Processing/qa/statistics_30m.txt
```

**Extract key statistics:**

```bash
# Extract just the band statistics
gdalinfo -stats ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif | grep -A 10 "Band 1"
```

**Look for:**

```
Band 1 Block=512x512 Type=Float32 ColorInterp=Gray
  Minimum=123.456, Maximum=2456.789, Mean=1234. 567, StdDev=345.678
  NoData Value=-9999
```

| Statistic | Typical Range | What It Means |
|-----------|---------------|--------------|
| **Minimum** | 0-500 m | Lowest elevation (valleys) |
| **Maximum** | 2000-3000 m | Highest elevation (mountains) |
| **Mean** | 1000-1500 m | Average elevation |
| **StdDev** | 300-600 m | Variation in terrain |

### Step 7.2: Create Metadata Summary

Document final product specifications.

```bash
# Create comprehensive metadata file
cat > ~/DEM_Processing/qa/final_metadata_30m.txt << 'EOF'
LInOG IfSAR DEM Final Product Metadata
======================================

PRODUCT INFORMATION:
File Name: linog_mosaiced_ifsar_30m_wgs84.tif
Processing Date: $(date)
Processing Location: ~/DEM_Processing/final/30m/

SPECIFICATIONS:
Coordinate Reference System: EPSG:4326 (WGS 84)
Pixel Size: 30 meters × 30 meters
Data Type: Float32 (32-bit floating point)
Number of Bands: 1 (single band DEM)
Compression: LZW (lossless)
Tiling: Yes (512 × 512 internal tiles)

SOURCE DATA:
Original Resolution: 5 meters
Original CRS: ESRI:102457 (PRS 1992 UTM Zone 51N)
Source Format: . bil (Band Interleaved by Line)
Provinces Included: Ilocos Sur, La Union, Pangasinan, Benguet

PROCESSING STEPS:
1. Merged provincial tiles (5m resolution)
2.  Reprojected from PRS 1992 to WGS84
3. Merged all provinces
4. Downsampled to 30m resolution

NODATA VALUE: -9999
EOF

# Add actual statistics
echo "" >> ~/DEM_Processing/qa/final_metadata_30m. txt
echo "STATISTICS:" >> ~/DEM_Processing/qa/final_metadata_30m.txt
gdalinfo -stats ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84. tif | grep -A 5 "Band 1" >> ~/DEM_Processing/qa/final_metadata_30m.txt

# Display
cat ~/DEM_Processing/qa/final_metadata_30m. txt
```

### Step 7.3: Check for Data Gaps (NoData Areas)

Identify and quantify missing data.

```bash
# Count nodata pixels
gdal_calc. py \
    -A ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif \
    --outfile=~/DEM_Processing/working/temp/nodata_count.tif \
    --calc="(A==-9999)*1" \
    --type=Byte \
    --NoDataValue=0

# Get statistics
echo "NoData Analysis" > ~/DEM_Processing/qa/nodata_analysis.txt
echo "===============" >> ~/DEM_Processing/qa/nodata_analysis.txt

gdalinfo -stats ~/DEM_Processing/working/temp/nodata_count.tif | grep -A 2 "Band 1" >> ~/DEM_Processing/qa/nodata_analysis.txt

# Calculate coverage percentage
total_pixels=$(gdalinfo ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif | grep "Size is" | awk '{print $4 * $6}' | tr -d ',')
echo "" >> ~/DEM_Processing/qa/nodata_analysis.txt
echo "Total Pixels: $total_pixels" >> ~/DEM_Processing/qa/nodata_analysis.txt

cat ~/DEM_Processing/qa/nodata_analysis.txt
```

**Interpretation:**

- If most pixels have valid data: ✓ Good
- If > 5% NoData pixels: May indicate coverage gaps
- If > 20% NoData pixels: Significant gaps; may need to fill

### Step 7.4: Create Hillshade Visualization

Generate hillshade for visual QA.

```bash
# Create hillshade for visual inspection
gdaldem hillshade \
    -z 2. 0 \
    -s 1. 0 \
    -az 315 \
    -alt 45 \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif \
    ~/DEM_Processing/qa/linog_hillshade_30m.tif
```

**Command Breakdown:**

```bash
gdaldem hillshade           # Create hillshade visualization
    -z 2.0                  # -z: Vertical exaggeration (2x)
    -s 1. 0                  # -s: Scale (1 = ratio of DEM units to distance)
    -az 315                 # -az: Azimuth of light source (315° = NW)
    -alt 45                 # -alt: Altitude of light source (45°)
    dem_input. tif           # Input DEM
    hillshade_output.tif    # Output hillshade
```

**Parameter Explanations:**

| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| `-z` | Vertical exaggeration | 1-3 (higher = more dramatic) |
| `-s` | Scale factor | 1 (auto-detect) or 0.0-1.0 |
| `-az` | Azimuth (light direction) | 315° (NW is typical) |
| `-alt` | Altitude (light angle) | 45° (45° above horizon) |

**What hillshade shows:**
- Terrain surface illuminated from NW
- Dark areas = valleys (shadows)
- Light areas = hills (illuminated)
- Useful for visual inspection
- Open in QGIS to view: `Layer → Add Layer → Add Raster Layer`

### Step 7.5: Validate Extent Boundaries

Ensure coverage is complete and logical.

```bash
# Extract geographic extent
echo "Geographic Extent (Bounding Box)" > ~/DEM_Processing/qa/extent_info.txt
echo "=================================" >> ~/DEM_Processing/qa/extent_info.txt
echo "" >> ~/DEM_Processing/qa/extent_info.txt

gdalinfo ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif | grep -A 4 "Corner Coordinates" >> ~/DEM_Processing/qa/extent_info. txt

cat ~/DEM_Processing/qa/extent_info.txt
```

**Expected output:**

```
Corner Coordinates:
Upper Left  (120.0000000, 17.5000000)
Lower Left  (120.0000000, 15.0000000)
Upper Right (122.5000000, 17.5000000)
Lower Right (122. 5000000, 15.0000000)
Center      (121.2500000, 16.2500000)
```

**What to check:**

| Check | Criteria | Status |
|-------|----------|--------|
| **Latitude range** | 14°N - 18°N (Philippines) | ✓ Should make sense |
| **Longitude range** | 120°E - 122°E (Philippines) | ✓ Should make sense |
| **Coverage area** | Should cover study region | ✓ Verify visually |
| **No extreme values** | Lat -90 to +90, Lon -180 to +180 | ✓ Should be reasonable |

### Step 7. 6: Create QA Report

Comprehensive report documenting all QA checks.

```bash
# Create comprehensive QA report
cat > ~/DEM_Processing/qa/QA_REPORT_30m.txt << 'EOF'
====================================
LInOG IfSAR DEM - Quality Assurance Report
====================================

FINAL PRODUCT: linog_mosaiced_ifsar_30m_wgs84.tif
REPORT DATE: $(date)
PROCESSOR: [Your Name]

1. FILE SPECIFICATIONS
======================
✓ Format: GeoTIFF
✓ CRS: EPSG:4326 (WGS 84)
✓ Resolution: 30m × 30m
✓ Data Type: Float32
✓ Compression: LZW (lossless)
✓ Tiling: Yes

2. DATA COVERAGE
================
EOF

# Add coverage statistics
gdalinfo -stats ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif | grep -A 10 "Band 1" >> ~/DEM_Processing/qa/QA_REPORT_30m.txt

# Continue report
cat >> ~/DEM_Processing/qa/QA_REPORT_30m.txt << 'EOF'

3. GEOGRAPHIC EXTENT
====================
EOF

gdalinfo ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif | grep -A 4 "Corner Coordinates" >> ~/DEM_Processing/qa/QA_REPORT_30m. txt

# Finish report
cat >> ~/DEM_Processing/qa/QA_REPORT_30m.txt << 'EOF'

4. PROVINCES INCLUDED
====================
✓ Ilocos Sur
✓ La Union
✓ Pangasinan
✓ Benguet

5. QUALITY CHECKS PERFORMED
============================
✓ CRS verification (WGS84 confirmed)
✓ Resolution verification (30m confirmed)
✓ Data type verification (Float32 confirmed)
✓ Extent verification (geographical bounds reasonable)
✓ NoData handling (value: -9999)
✓ Compression verification (LZW)
✓ Statistics computed

6. KNOWN ISSUES
===============
[Document any gaps or anomalies found]

7. APPROVAL STATUS
==================
✓ READY FOR USE
✓ Compatible with ISCE2 processing
✓ Suitable for geospatial analysis

RECOMMENDATIONS:
- Store this file with backup
- Document provenance and processing steps
- Validate against external DEM sources
- Use in conjunction with appropriate metadata

Report Generated: $(date)
EOF

# Display report
cat ~/DEM_Processing/qa/QA_REPORT_30m.txt
```

---

## Troubleshooting

### Problem 1: Gap Between Provinces After Merge

**Symptom:** Merged file shows gap between Ilocos Sur and La Union

**Cause:** One province's mosaic doesn't extend far enough to cover overlap area

**Diagnosis:**

```bash
# Check extent of each provincial file
gdalinfo ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif | grep -A 4 "Corner Coordinates"
gdalinfo ~/DEM_Processing/working/provincial_wgs84/la_union_5m_wgs84.tif | grep -A 4 "Corner Coordinates"

# Compare extents - do they overlap or have a gap?
```

**Solution 1: Use Priority-Based Merge**

```bash
# Use gdalwarp instead of gdal_merge. py
# List province with complete coverage FIRST
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -srcnodata -9999 \
    -dstnodata -9999 \
    ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif \
    ~/DEM_Processing/working/provincial_wgs84/la_union_5m_wgs84. tif \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_priority.tif
```

Ilocos Sur listed first = its data takes priority in overlap areas.

**Solution 2: Fill Gap by Interpolation**

```bash
# After merging, fill nodata areas with interpolation
gdal_fillnodata. py \
    -md 500 \
    -si 2 \
    -b 1 \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_filled.tif
```

Parameters:
- `-md 500`: Search within 500 pixels
- `-si 2`: Apply 2 smoothing iterations
- `-b 1`: Process band 1

**Solution 3: Document Gap and Accept**

If gap is in ocean or uninhabited area:

```bash
# Document in report
cat >> ~/DEM_Processing/logs/processing_notes.txt << 'EOF'
Gap between Ilocos Sur and La Union:
- Location: [specific coordinates]
- Size: [dimensions]
- Reason: Source data doesn't cover this area
- Impact: No impact (ocean/uninhabited area)
- Resolution: Documented as data limitation
EOF
```

---

### Problem 2: CRS Mismatch Error During Reprojection

**Symptom:** Error message mentions "different projections" or "geotransform"

**Cause:** Input CRS not correctly detected by GDAL

**Solution:**

```bash
# Explicitly specify source CRS
gdalwarp \
    -s_srs ESRI:102457 \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    input. tif \
    output.tif
```

Add `-s_srs ESRI:102457` to explicitly specify source CRS.

**Verify CRS is recognized:**

```bash
# Check what GDAL thinks the CRS is
gdalinfo input.tif | grep -i "EPSG\|ESRI\|PROJCRS"

# Force GDAL to recognize correct CRS
gdal_translate \
    -a_srs ESRI:102457 \
    input.tif \
    input_crs_fixed.tif
```

---

### Problem 3: Out of Memory Error During Merge

**Symptom:** Process crashes with "memory allocation" error

**Cause:** Files too large for available RAM

**Solution 1: Process in Smaller Batches**

```bash
# Merge first 2-3 provinces
gdal_merge.py \
    -o batch1_merged.tif \
    ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif \
    ~/DEM_Processing/working/provincial_wgs84/la_union_5m_wgs84. tif

# Merge remaining provinces
gdal_merge.py \
    -o batch2_merged.tif \
    ~/DEM_Processing/working/provincial_wgs84/pangasinan_5m_wgs84.tif \
    ~/DEM_Processing/working/provincial_wgs84/benguet_5m_wgs84.tif

# Finally merge the two batches
gdal_merge.py \
    -o final_merged.tif \
    batch1_merged.tif \
    batch2_merged.tif
```

**Solution 2: Use VRT (Virtual Raster)**

```bash
# VRT uses less memory (no data copying)
gdalbuildvrt \
    merged_virtual.vrt \
    ~/DEM_Processing/working/provincial_wgs84/*. tif

# Later convert to GeoTIFF when ready
gdal_translate \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    merged_virtual.vrt \
    merged_final.tif
```

See [VRT Alternative Workflow](#vrt-alternative) below.

---

### Problem 4: Seams Visible at Provincial Boundaries

**Symptom:** Sharp lines or color transitions visible where provinces meet

**Cause:** Normal for tiled data; provincial tiles have slightly different processing history

**Solution 1: Accept Seams (Recommended)**

Seams are expected in tiled DEMs and are acceptable.  They represent real tile boundaries.

**Solution 2: Apply Smoothing**

```bash
# Apply median filter to smooth seams
gdaldem color-relief \
    -of GTiff \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif \
    ramp.txt \
    ~/DEM_Processing/final/30m/linog_smoothed_30m. tif
```

**Solution 3: Use Cubic Resampling**

Reprocess with cubic resampling instead of bilinear:

```bash
# Use cubic resampling (smoother)
gdalwarp \
    -tr 30 30 \
    -r cubic \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_cubic.tif
```

**Resampling Method Comparison:**

| Method | Command | Effect on Seams |
|--------|---------|-----------------|
| Nearest | `-r near` | ❌ Keeps seams sharp |
| Bilinear | `-r bilinear` | ⚠️ Slight smoothing |
| Cubic | `-r cubic` | ✓ Better smoothing |
| Cubic Spline | `-r cubicspline` | ✓✓ Best smoothing |
| Lanczos | `-r lanczos` | ✓✓ High quality |

---

### Problem 5: NoData Values Not Recognized

**Symptom:** Gaps appear as black (0) or extreme values instead of transparent

**Cause:** NoData value not properly set or recognized

**Diagnosis:**

```bash
# Check current nodata value
gdalinfo input.tif | grep "NoData"
```

**Solution 1: Set NoData Value Explicitly**

```bash
# Set nodata value to -9999
gdal_translate \
    -a_nodata -9999 \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_nodata_fixed.tif
```

**Command Explanation:**

| Parameter | Purpose |
|-----------|---------|
| `-a_nodata -9999` | Assign -9999 as nodata value |

**Solution 2: Replace Incorrect NoData Values**

If nodata is currently 0 but should be -9999:

```bash
# Replace 0 with -9999
gdal_calc.py \
    -A ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif \
    --outfile=~/DEM_Processing/final/30m/linog_nodata_corrected.tif \
    --calc="numpy.where(A==0, -9999, A)" \
    --NoDataValue=-9999 \
    --type=Float32
```

**Command Breakdown:**

```bash
gdal_calc.py                           # Raster calculator tool
    -A input.tif                       # Input raster as variable A
    --outfile=output.tif               # Output file path
    --calc="numpy.where(A==0,-9999,A)" # Replace 0 with -9999
    --NoDataValue=-9999                # Set output nodata value
    --type=Float32                     # Output data type
```

**What the calculation does:**

```
numpy.where(A==0, -9999, A)
         │     │      │
         │     │      └── Else: keep original value
         │     └── If true: replace with -9999
         └── Condition: is pixel value 0?
```

---

### Problem 6: File Too Large / Processing Too Slow

**Symptom:** Processing takes hours or seems stuck

**Cause:** Large file size; inefficient processing parameters

**Solution 1: Use Tiling and Compression**

Always include these creation options:

```bash
gdal_merge.py \
    -o output. tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -co BLOCKXSIZE=512 \
    -co BLOCKYSIZE=512 \
    input1.tif input2.tif
```

**Creation Options Explained:**

| Option | Purpose | Benefit |
|--------|---------|---------|
| `COMPRESS=LZW` | Lossless compression | Reduces file size 40-60% |
| `TILED=YES` | Internal tiling | Faster random access |
| `BIGTIFF=YES` | BigTIFF format | Support files > 4GB |
| `BLOCKXSIZE=512` | Tile width | Optimal read size |
| `BLOCKYSIZE=512` | Tile height | Optimal read size |

**Solution 2: Process in Parallel (Multi-threaded)**

```bash
# Set GDAL to use multiple CPU cores
export GDAL_NUM_THREADS=ALL_CPUS

# Now run merge (will use all cores)
gdal_merge. py \
    -o output.tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    input1.tif input2.tif
```

**Solution 3: Use Overviews (Pyramids)**

After creating final file, add overviews for faster viewing:

```bash
# Add overviews (pyramids) for faster display
gdaladdo \
    -r average \
    ~/DEM_Processing/final/30m/linog_mosaiced_ifsar_30m_wgs84.tif \
    2 4 8 16 32
```

**Command Explanation:**

| Parameter | Purpose |
|-----------|---------|
| `-r average` | Use average resampling for overviews |
| `2 4 8 16 32` | Overview levels (1/2, 1/4, 1/8, etc.) |

---

### Problem 7: Corrupt or Incomplete Output File

**Symptom:** Output file is 0 bytes or can't be opened

**Cause:** Process interrupted; disk full; permission error

**Solution 1: Check Disk Space**

```bash
# Check available disk space
df -h ~/DEM_Processing

# Expected: At least 50GB free
```

**Solution 2: Check Permissions**

```bash
# Ensure write permissions
ls -la ~/DEM_Processing/final/30m/

# Fix permissions if needed
chmod 755 ~/DEM_Processing/final/30m/
```

**Solution 3: Run with Verbose Output**

```bash
# Add --debug flag to see detailed progress
gdal_merge.py \
    --debug on \
    -o output.tif \
    -of GTiff \
    input1.tif input2.tif 2>&1 | tee merge_debug.log
```

**Solution 4: Validate Output**

```bash
# Check if file is valid GeoTIFF
gdalinfo output. tif

# If error, file is corrupt - delete and retry
rm output.tif
```

---

## VRT Alternative Workflow {#vrt-alternative}

VRT (Virtual Raster) is a lightweight alternative to gdal_merge. py. 

### What is VRT?

- VRT = Virtual Raster Tile
- XML file that references source rasters
- Does NOT copy data (very fast)
- Small file size (KB instead of GB)
- Requires source files to remain available

### When to Use VRT

| Use VRT When | Use gdal_merge.py When |
|--------------|------------------------|
| Testing workflow | Final product needed |
| Limited disk space | Standalone file required |
| Quick inspection | Archiving/sharing |
| Intermediate steps | Source files may be removed |

### VRT Workflow

**Step 1: Create VRT for Provincial Tiles**

```bash
# Create VRT for each province
gdalbuildvrt \
    ~/DEM_Processing/working/provincial_vrt/ilocos_sur. vrt \
    ~/DEM_Processing/raw_data/ilocos_sur/*. bil
```

**Command Explanation:**

```bash
gdalbuildvrt                    # Tool: build Virtual Raster
    output.vrt                  # Output VRT file
    input1.bil input2.bil ...    # Input files (wildcards OK)
```

**Step 2: Batch Create VRTs for All Provinces**

```bash
# Create VRT for all provinces
for province_dir in ~/DEM_Processing/raw_data/*/; do
    province=$(basename "$province_dir")
    echo "Creating VRT for: $province"
    
    gdalbuildvrt \
        "~/DEM_Processing/working/provincial_vrt/${province}. vrt" \
        "${province_dir}"*. bil
    
    echo "✓ Created: ${province}.vrt"
done
```

**Step 3: Create Master VRT from All Provincial VRTs**

```bash
# Create master VRT combining all provinces
gdalbuildvrt \
    -resolution highest \
    -r bilinear \
    ~/DEM_Processing/final/5m/linog_master. vrt \
    ~/DEM_Processing/working/provincial_vrt/*.vrt
```

**Parameters:**

| Parameter | Purpose |
|-----------|---------|
| `-resolution highest` | Use highest resolution from inputs |
| `-r bilinear` | Resampling method for misaligned pixels |

**Step 4: Convert VRT to GeoTIFF (Final)**

When ready for final product:

```bash
# Convert VRT to GeoTIFF
gdal_translate \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    ~/DEM_Processing/final/5m/linog_master.vrt \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m. tif
```

**VRT vs gdal_merge. py Comparison:**

| Aspect | VRT (gdalbuildvrt) | gdal_merge. py |
|--------|-------------------|---------------|
| **Speed** | ⚡ Instant (seconds) | 🐢 Minutes to hours |
| **Disk usage** | 💾 ~10 KB | 💿 ~5 GB |
| **Memory** | ✓ Very low | ⚠️ High |
| **Portability** | ❌ Needs source files | ✓ Standalone |
| **Best for** | Intermediate steps | Final products |

---

## Complete Automation Scripts

### Master Processing Script

Save this as `~/DEM_Processing/scripts/process_all.sh`:

```bash
#!/bin/bash
#===============================================================================
# LInOG IfSAR DEM Processing - Master Script
#===============================================================================
# Description: Complete workflow for DEM mosaicking and downsampling
# Author: [Your Name]
# Date: November 2025
# Usage: ./process_all.sh
#===============================================================================

set -e  # Exit immediately if any command fails

#-------------------------------------------------------------------------------
# CONFIGURATION
#-------------------------------------------------------------------------------

# Directory paths
export DEM_ROOT="$HOME/DEM_Processing"
export RAW_DATA="$DEM_ROOT/raw_data"
export WORK_MERGE="$DEM_ROOT/working/provincial_merge"
export WORK_WGS84="$DEM_ROOT/working/provincial_wgs84"
export FINAL_5M="$DEM_ROOT/final/5m"
export FINAL_30M="$DEM_ROOT/final/30m"
export LOGS="$DEM_ROOT/logs"
export QA="$DEM_ROOT/qa"

# Processing parameters
NODATA_VALUE="-9999"
TARGET_CRS="EPSG:4326"
RESAMPLING="bilinear"
COMPRESSION="LZW"

# Output filenames
OUTPUT_5M="linog_mosaiced_ifsar_5m_wgs84.tif"
OUTPUT_30M="linog_mosaiced_ifsar_30m_wgs84. tif"

# Timestamp for logs
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
LOGFILE="$LOGS/processing_${TIMESTAMP}.log"

#-------------------------------------------------------------------------------
# FUNCTIONS
#-------------------------------------------------------------------------------

# Print header
print_header() {
    echo ""
    echo "========================================"
    echo "$1"
    echo "========================================"
    echo ""
}

# Print step
print_step() {
    echo "[$(date +%H:%M:%S)] $1"
}

# Check if command exists
check_command() {
    if ! command -v $1 &> /dev/null; then
        echo "ERROR: $1 is not installed"
        exit 1
    fi
}

#-------------------------------------------------------------------------------
# INITIALIZATION
#-------------------------------------------------------------------------------

print_header "LInOG IfSAR DEM Processing Pipeline"
echo "Started at: $(date)"
echo "Log file: $LOGFILE"
echo ""

# Check GDAL is installed
check_command gdalinfo
check_command gdal_merge. py
check_command gdalwarp
check_command gdal_translate

# Create directories
mkdir -p "$WORK_MERGE" "$WORK_WGS84" "$FINAL_5M" "$FINAL_30M" "$LOGS" "$QA"

# Start logging
exec > >(tee -a "$LOGFILE") 2>&1

#-------------------------------------------------------------------------------
# PHASE 1: DATA INVENTORY
#-------------------------------------------------------------------------------

print_header "PHASE 1: Data Inventory"

print_step "Counting files per province..."
for province_dir in "$RAW_DATA"/*/; do
    province=$(basename "$province_dir")
    count=$(find "$province_dir" -name "*.bil" -type f | wc -l)
    echo "  $province: $count files"
done

#-------------------------------------------------------------------------------
# PHASE 2: PROVINCIAL MERGE
#-------------------------------------------------------------------------------

print_header "PHASE 2: Provincial Tile Merging"

for province_dir in "$RAW_DATA"/*/; do
    province=$(basename "$province_dir")
    output_file="$WORK_MERGE/${province}_5m.tif"
    
    # Skip if already exists
    if [ -f "$output_file" ]; then
        print_step "Skipping $province (already merged)"
        continue
    fi
    
    print_step "Merging: $province"
    
    gdal_merge.py \
        -o "$output_file" \
        -of GTiff \
        -co COMPRESS=$COMPRESSION \
        -co TILED=YES \
        -co BIGTIFF=YES \
        -n $NODATA_VALUE \
        -a_nodata $NODATA_VALUE \
        "${province_dir}"*. bil
    
    print_step "✓ Complete: $province"
done

#-------------------------------------------------------------------------------
# PHASE 3: CRS REPROJECTION
#-------------------------------------------------------------------------------

print_header "PHASE 3: CRS Standardization (to WGS84)"

for merged_tif in "$WORK_MERGE"/*. tif; do
    province=$(basename "$merged_tif" _5m.tif)
    output_file="$WORK_WGS84/${province}_5m_wgs84.tif"
    
    # Skip if already exists
    if [ -f "$output_file" ]; then
        print_step "Skipping $province (already reprojected)"
        continue
    fi
    
    print_step "Reprojecting: $province"
    
    gdalwarp \
        -t_srs $TARGET_CRS \
        -r $RESAMPLING \
        -co COMPRESS=$COMPRESSION \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$merged_tif" \
        "$output_file"
    
    print_step "✓ Complete: $province"
done

#-------------------------------------------------------------------------------
# PHASE 4: FULL MOSAIC MERGE
#-------------------------------------------------------------------------------

print_header "PHASE 4: Full Mosaic Merge"

output_5m="$FINAL_5M/$OUTPUT_5M"

if [ -f "$output_5m" ]; then
    print_step "Skipping full merge (file exists)"
else
    print_step "Merging all provinces..."
    
    gdal_merge.py \
        -o "$output_5m" \
        -of GTiff \
        -co COMPRESS=$COMPRESSION \
        -co TILED=YES \
        -co BIGTIFF=YES \
        -n $NODATA_VALUE \
        -a_nodata $NODATA_VALUE \
        "$WORK_WGS84"/*. tif
    
    print_step "✓ Full mosaic created: $OUTPUT_5M"
fi

#-------------------------------------------------------------------------------
# PHASE 5: DOWNSAMPLING
#-------------------------------------------------------------------------------

print_header "PHASE 5: Downsampling (5m → 30m)"

output_30m="$FINAL_30M/$OUTPUT_30M"

if [ -f "$output_30m" ]; then
    print_step "Skipping downsampling (file exists)"
else
    print_step "Downsampling to 30m resolution..."
    
    gdalwarp \
        -tr 30 30 \
        -r $RESAMPLING \
        -co COMPRESS=$COMPRESSION \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$output_5m" \
        "$output_30m"
    
    print_step "✓ Downsampled file created: $OUTPUT_30M"
fi

#-------------------------------------------------------------------------------
# PHASE 6: QUALITY ASSURANCE
#-------------------------------------------------------------------------------

print_header "PHASE 6: Quality Assurance"

print_step "Generating statistics..."
gdalinfo -stats "$output_30m" > "$QA/statistics_30m.txt"

print_step "Creating hillshade..."
gdaldem hillshade \
    -z 2. 0 \
    -az 315 \
    -alt 45 \
    "$output_30m" \
    "$QA/hillshade_30m.tif"

print_step "File size comparison..."
echo "5m:  $(ls -lh "$output_5m" | awk '{print $5}')"
echo "30m: $(ls -lh "$output_30m" | awk '{print $5}')"

#-------------------------------------------------------------------------------
# COMPLETION
#-------------------------------------------------------------------------------

print_header "PROCESSING COMPLETE"

echo "Final Products:"
echo "  5m:  $output_5m"
echo "  30m: $output_30m"
echo ""
echo "QA Files:"
echo "  Statistics: $QA/statistics_30m. txt"
echo "  Hillshade:  $QA/hillshade_30m.tif"
echo ""
echo "Log File: $LOGFILE"
echo ""
echo "Completed at: $(date)"
echo ""
```

**Make Script Executable:**

```bash
# Make executable
chmod +x ~/DEM_Processing/scripts/process_all.sh

# Run the script
cd ~/DEM_Processing
./scripts/process_all.sh
```

---

### Gap Fixing Script

Save as `~/DEM_Processing/scripts/fix_gaps.sh`:

```bash
#!/bin/bash
#===============================================================================
# Gap Fixing Script for DEM Mosaics
#===============================================================================
# Description: Fixes gaps in merged DEM files using interpolation
# Usage: ./fix_gaps.sh input.tif output. tif [search_radius]
#===============================================================================

# Check arguments
if [ "$#" -lt 2 ]; then
    echo "Usage: $0 input.tif output.tif [search_radius]"
    echo ""
    echo "Arguments:"
    echo "  input.tif      - Input file with gaps"
    echo "  output.tif     - Output file (gap-filled)"
    echo "  search_radius  - Search radius in pixels (default: 500)"
    echo ""
    echo "Example:"
    echo "  ./fix_gaps.sh merged_with_gaps.tif merged_filled.tif 500"
    exit 1
fi

INPUT="$1"
OUTPUT="$2"
RADIUS="${3:-500}"  # Default 500 if not specified

echo "Gap Filling Script"
echo "=================="
echo "Input:  $INPUT"
echo "Output: $OUTPUT"
echo "Search Radius: $RADIUS pixels"
echo ""

# Check input file exists
if [ ! -f "$INPUT" ]; then
    echo "ERROR: Input file not found: $INPUT"
    exit 1
fi

# Run gap filling
echo "Starting gap fill..."
gdal_fillnodata.py \
    -md "$RADIUS" \
    -si 2 \
    -b 1 \
    "$INPUT" \
    "$OUTPUT"

# Verify output
if [ -f "$OUTPUT" ]; then
    echo ""
    echo "✓ Gap filling complete!"
    echo ""
    echo "File sizes:"
    echo "  Input:  $(ls -lh "$INPUT" | awk '{print $5}')"
    echo "  Output: $(ls -lh "$OUTPUT" | awk '{print $5}')"
else
    echo "ERROR: Output file not created"
    exit 1
fi
```

**Usage:**

```bash
# Make executable
chmod +x ~/DEM_Processing/scripts/fix_gaps.sh

# Run gap fixing
./scripts/fix_gaps.sh \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_wgs84.tif \
    ~/DEM_Processing/final/5m/linog_mosaiced_ifsar_5m_filled.tif \
    500
```

---

### Priority Merge Script

Save as `~/DEM_Processing/scripts/priority_merge.sh`:

```bash
#!/bin/bash
#===============================================================================
# Priority-Based Merge Script
#===============================================================================
# Description: Merges files with priority order (first file = highest priority)
# Usage: ./priority_merge.sh output.tif file1.tif file2.tif [file3.tif ...]
#===============================================================================

# Check arguments
if [ "$#" -lt 3 ]; then
    echo "Usage: $0 output. tif file1. tif file2. tif [file3.tif ...]"
    echo ""
    echo "Files are processed in order - first file has highest priority."
    echo "In overlap regions, first file's data is used."
    echo ""
    echo "Example:"
    echo "  ./priority_merge.sh merged. tif ilocos_sur.tif la_union.tif"
    exit 1
fi

OUTPUT="$1"
shift  # Remove first argument (output) from list

echo "Priority Merge Script"
echo "====================="
echo "Output: $OUTPUT"
echo ""
echo "Input files (in priority order):"

count=1
for file in "$@"; do
    echo "  $count.  $(basename $file)"
    ((count++))
done

echo ""
echo "Starting priority merge..."

# Use gdalwarp for priority-based merge
gdalwarp \
    -t_srs EPSG:4326 \
    -r bilinear \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -srcnodata -9999 \
    -dstnodata -9999 \
    "$@" \
    "$OUTPUT"

# Verify output
if [ -f "$OUTPUT" ]; then
    echo ""
    echo "✓ Priority merge complete!"
    echo "Output: $OUTPUT"
    echo "Size: $(ls -lh "$OUTPUT" | awk '{print $5}')"
else
    echo "ERROR: Output file not created"
    exit 1
fi
```

**Usage:**

```bash
# Make executable
chmod +x ~/DEM_Processing/scripts/priority_merge.sh

# Run priority merge (Ilocos Sur first = highest priority)
./scripts/priority_merge.sh \
    ~/DEM_Processing/final/5m/linog_priority_merged.tif \
    ~/DEM_Processing/working/provincial_wgs84/ilocos_sur_5m_wgs84.tif \
    ~/DEM_Processing/working/provincial_wgs84/la_union_5m_wgs84.tif \
    ~/DEM_Processing/working/provincial_wgs84/pangasinan_5m_wgs84. tif
```

---

## Reference Guide

### Quick Command Reference

| Task | Command |
|------|---------|
| **Inspect file** | `gdalinfo file.tif` |
| **Inspect with stats** | `gdalinfo -stats file. tif` |
| **Merge files** | `gdal_merge.py -o out.tif in1.tif in2.tif` |
| **Reproject** | `gdalwarp -t_srs EPSG:4326 in. tif out.tif` |
| **Resample** | `gdalwarp -tr 30 30 -r bilinear in.tif out. tif` |
| **Set nodata** | `gdal_translate -a_nodata -9999 in.tif out. tif` |
| **Fill gaps** | `gdal_fillnodata.py -md 500 in.tif out.tif` |
| **Create VRT** | `gdalbuildvrt out.vrt in1.tif in2.tif` |
| **Convert format** | `gdal_translate -of GTiff in.vrt out.tif` |
| **Create hillshade** | `gdaldem hillshade dem.tif hillshade.tif` |
| **Add overviews** | `gdaladdo -r average file.tif 2 4 8 16` |

### Common Flag Reference

| Flag | Purpose | Example |
|------|---------|---------|
| `-o` | Output file | `-o output.tif` |
| `-of` | Output format | `-of GTiff` |
| `-t_srs` | Target CRS | `-t_srs EPSG:4326` |
| `-s_srs` | Source CRS | `-s_srs ESRI:102457` |
| `-tr` | Target resolution | `-tr 30 30` |
| `-r` | Resampling method | `-r bilinear` |
| `-n` | Input nodata | `-n -9999` |
| `-a_nodata` | Assign nodata | `-a_nodata -9999` |
| `-srcnodata` | Source nodata | `-srcnodata -9999` |
| `-dstnodata` | Destination nodata | `-dstnodata -9999` |
| `-co` | Creation option | `-co COMPRESS=LZW` |

### Creation Options Reference

| Option | Values | Purpose |
|--------|--------|---------|
| `COMPRESS` | `NONE`, `LZW`, `DEFLATE`, `ZSTD` | Compression type |
| `TILED` | `YES`, `NO` | Enable internal tiling |
| `BIGTIFF` | `YES`, `NO`, `IF_SAFER` | BigTIFF format |
| `BLOCKXSIZE` | `128`, `256`, `512` | Tile width |
| `BLOCKYSIZE` | `128`, `256`, `512` | Tile height |
| `PREDICTOR` | `1`, `2`, `3` | Compression predictor |

### CRS Reference

| CRS Code | Name | Region |
|----------|------|--------|
| `EPSG:4326` | WGS 84 | Global (lat/lon) |
| `EPSG:32651` | WGS 84 / UTM Zone 51N | Philippines (west) |
| `EPSG:32652` | WGS 84 / UTM Zone 52N | Philippines (east) |
| `ESRI:102457` | PRS 1992 / UTM Zone 51N | Philippines (local) |
| `ESRI:102458` | PRS 1992 / UTM Zone 52N | Philippines (local) |

### Resampling Methods Reference

| Method | Command | Best For |
|--------|---------|----------|
| Nearest Neighbor | `-r near` | Categorical data only |
| Bilinear | `-r bilinear` | DEM (recommended) |
| Cubic | `-r cubic` | Smooth DEM |
| Cubic Spline | `-r cubicspline` | Very smooth DEM |
| Lanczos | `-r lanczos` | High-quality resampling |
| Average | `-r average` | Statistical accuracy |
| Mode | `-r mode` | Categorical data |
| Max | `-r max` | Maximum value |
| Min | `-r min` | Minimum value |

---

## Final Checklist

### Before Starting

```
☐ GDAL installed and working (gdalinfo --version)
☐ Directory structure created
☐ Raw data copied to raw_data/ directory
☐ Sufficient disk space (50GB+ free)
☐ All . bil files have accompanying .hdr files
```

### After Provincial Merge

```
☐ All provinces have merged . tif files
☐ File sizes are reasonable (larger than single tiles)
☐ No error messages in logs
☐ gdalinfo shows correct CRS and resolution
```

### After CRS Reprojection

```
☐ All files show EPSG:4326 (WGS 84)
☐ Pixel size is in degrees (~0.000045)
☐ No files show UTM projection
☐ File sizes similar to before reprojection
```

### After Full Mosaic

```
☐ Single merged file created
☐ Covers entire study area
☐ No gaps between provinces (or documented)
☐ Statistics computed and reasonable
```

### After Downsampling

```
☐ 30m file created
☐ File size ~36x smaller than 5m
☐ Resolution is 30m (verified with gdalinfo)
☐ CRS still EPSG:4326
```

### Quality Assurance

```
☐ Statistics generated and reviewed
☐ Hillshade created for visual inspection
☐ Extent boundaries are reasonable
☐ NoData areas documented
☐ QA report created
☐ Final product ready for ISCE2
```

---

## Authors & Acknowledgments

- **Processed by:** Ariel & Aian
- **Project Lead:** JD
- **Project:** LInOG (Land Information on Geohazards)
- **Date:** November 2025

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1. 0 | 2025-11-28 | Ariel | Initial workflow documentation |
| 1.1 | 2025-11-29 | Ariel | Added troubleshooting and scripts |

---

## License

This documentation is part of the LInOG project. 
Internal use only. 
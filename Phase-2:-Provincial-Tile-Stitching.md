# Phase 2: Provincial Tile Stitching

> **Objective:** Merge individual DEM tiles into seamless provincial mosaics using VRT or gdal_merge.py. 

---

## Overview

Each province contains multiple DEM tiles that need to be combined into a single mosaic. We have two methods:

| Method | Tool | Speed | Disk Space | Best For |
|--------|------|-------|------------|----------|
| **Method A** | `gdalbuildvrt` | ⚡ Very fast | Minimal | Intermediate steps |
| **Method B** | `gdal_merge. py` | 🐢 Slower | Large | Final products |

**Recommendation:** Use VRT (Method A) for initial processing, then convert to GeoTIFF for final products.

---

## Method A: Using VRT (Virtual Raster)

### What is VRT?

VRT (Virtual Raster) is an XML file that references source rasters without copying data. It acts as a "virtual mosaic" that:

- ✅ Creates instantly (no data copying)
- ✅ Uses minimal disk space (KB instead of GB)
- ✅ Maintains link to original files
- ✅ Can be used as input for other GDAL tools

### Step 2.1: Create VRT for Single Province

#### Command

```bash
# Create a VRT file for Ilocos Sur province
# This combines all . bil tiles into a virtual mosaic

gdalbuildvrt \
    working/01_provincial_vrt/ilocos_sur. vrt \
    raw_data/ilocos_sur/*. bil
```

#### Explanation (Line by Line)

```bash
gdalbuildvrt \
    # GDAL utility to create Virtual Raster files
    # Combines multiple rasters into a single virtual mosaic

    working/01_provincial_vrt/ilocos_sur.vrt \
    # OUTPUT: Path where the VRT file will be saved
    # . vrt extension is standard for Virtual Raster files

    raw_data/ilocos_sur/*.bil
    # INPUT: All .bil files in the ilocos_sur directory
    # The * wildcard matches all files ending with .bil
```

#### Parameter Reference

| Parameter | Description |
|-----------|-------------|
| `gdalbuildvrt` | Command to build Virtual Raster |
| First argument | Output VRT file path |
| Remaining arguments | Input raster files |

#### Expected Output

```
0... 10... 20...30...40...50...60... 70...80...90...100 - done. 
```

#### Verify VRT Creation

```bash
# Check the created VRT file
gdalinfo working/01_provincial_vrt/ilocos_sur.vrt
```

---

### Step 2.2: Create VRT for All Provinces (Batch)

#### Command

```bash
# Loop through all province directories
# Create a VRT for each province automatically

for province_dir in raw_data/*/; do
    
    # Extract province name from directory path
    # Example: "raw_data/ilocos_sur/" → "ilocos_sur"
    province_name=$(basename "$province_dir")
    
    # Display progress
    echo "Processing: $province_name"
    
    # Build VRT for this province
    gdalbuildvrt \
        "working/01_provincial_vrt/${province_name}.vrt" \
        "${province_dir}"*. bil
    
    # Confirm completion
    echo "✓ Created: working/01_provincial_vrt/${province_name}.vrt"
    echo ""

done | tee logs/vrt_creation. log
```

#### Explanation (Line by Line)

```bash
for province_dir in raw_data/*/; do
    # FOR LOOP: Iterate through each subdirectory in raw_data/
    # The */ pattern matches only directories (not files)
    # Example iterations: raw_data/ilocos_sur/, raw_data/la_union/, etc. 

    province_name=$(basename "$province_dir")
    # BASENAME: Extract just the directory name from full path
    # $(... ) is command substitution - captures output of basename
    # Example: "raw_data/ilocos_sur/" → "ilocos_sur"

    echo "Processing: $province_name"
    # ECHO: Display current province being processed
    # Helpful for monitoring progress

    gdalbuildvrt \
        "working/01_provincial_vrt/${province_name}. vrt" \
        "${province_dir}"*.bil
    # GDALBUILDVRT: Create VRT file
    # ${province_name} inserts the province name variable
    # ${province_dir}*. bil expands to all .bil files in that directory

    echo "✓ Created: working/01_provincial_vrt/${province_name}.vrt"
    # Confirmation message

done | tee logs/vrt_creation. log
    # DONE: End of loop
    # TEE: Display output AND save to log file simultaneously
```

#### Expected Output

```
Processing: ilocos_sur
0...10...20... 30...40...50...60...70... 80...90...100 - done. 
✓ Created: working/01_provincial_vrt/ilocos_sur. vrt

Processing: la_union
0...10... 20...30...40...50...60... 70...80...90...100 - done.
✓ Created: working/01_provincial_vrt/la_union. vrt

Processing: pangasinan
0...10...20...30...40... 50...60...70...80...90... 100 - done. 
✓ Created: working/01_provincial_vrt/pangasinan. vrt

... 
```

---

### Step 2.3: VRT with Advanced Options

#### Command (With All Options)

```bash
# Create VRT with advanced options for better control

gdalbuildvrt \
    -resolution highest \
    -r bilinear \
    -srcnodata -9999 \
    -vrtnodata -9999 \
    -overwrite \
    working/01_provincial_vrt/ilocos_sur.vrt \
    raw_data/ilocos_sur/*.bil
```

#### Explanation (Each Flag)

```bash
gdalbuildvrt \
    # GDAL utility to create Virtual Raster

    -resolution highest \
    # RESOLUTION: How to handle different input resolutions
    # Options:
    #   highest  - Use the smallest pixel size (highest resolution)
    #   lowest   - Use the largest pixel size (lowest resolution)
    #   average  - Use average of all pixel sizes
    #   user     - Specify custom resolution with -tr flag
    # For DEM data, "highest" preserves maximum detail

    -r bilinear \
    # RESAMPLING: Method for interpolating pixel values
    # Options:
    #   near      - Nearest neighbor (fastest, preserves exact values)
    #   bilinear  - Bilinear interpolation (smooth, good for DEM)
    #   cubic     - Cubic interpolation (smoother, more computation)
    #   cubicspline - Cubic spline (smoothest)
    #   lanczos   - Lanczos windowed sinc (high quality)
    #   average   - Average of all contributing pixels
    # For DEM data, "bilinear" is recommended

    -srcnodata -9999 \
    # SOURCE NODATA: Value in input files representing "no data"
    # This tells GDAL that -9999 means "missing data"
    # Pixels with this value will be treated as transparent

    -vrtnodata -9999 \
    # VRT NODATA: NoData value for the output VRT
    # Sets the nodata value in the VRT metadata
    # Should match -srcnodata for consistency

    -overwrite \
    # OVERWRITE: Replace existing VRT file if it exists
    # Without this, GDAL will error if file already exists

    working/01_provincial_vrt/ilocos_sur.vrt \
    # OUTPUT: Destination VRT file path

    raw_data/ilocos_sur/*.bil
    # INPUT: Source raster files to include
```

#### Complete Option Reference

| Flag | Description | Recommended Value |
|------|-------------|-------------------|
| `-resolution` | Resolution strategy | `highest` |
| `-r` | Resampling method | `bilinear` |
| `-srcnodata` | Input nodata value | `-9999` |
| `-vrtnodata` | Output nodata value | `-9999` |
| `-overwrite` | Replace existing file | (flag only) |
| `-separate` | Put each input in separate band | Not for DEM |
| `-allow_projection_difference` | Allow mixed CRS | Use with caution |
| `-te` | Target extent (xmin ymin xmax ymax) | Optional |
| `-tr` | Target resolution (xres yres) | Optional |
| `-tap` | Target aligned pixels | Optional |
| `-addalpha` | Add alpha band for transparency | Optional |

---

### Step 2.4: Verify VRT Files

#### Command

```bash
# Check properties of all created VRT files

echo "VRT File Verification"
echo "====================="
echo ""

for vrt_file in working/01_provincial_vrt/*.vrt; do
    
    # Get file name
    file_name=$(basename "$vrt_file")
    
    echo "File: $file_name"
    echo "---"
    
    # Extract key properties
    gdalinfo "$vrt_file" | grep -E "Size is|Pixel Size|PROJCRS|NoData"
    
    # Get file size
    file_size=$(ls -lh "$vrt_file" | awk '{print $5}')
    echo "VRT File Size: $file_size"
    
    echo ""

done | tee logs/vrt_verification.log
```

#### Expected Output

```
VRT File Verification
=====================

File: ilocos_sur. vrt
---
Size is 24000, 20000
Pixel Size = (5.000000000000000,-5.000000000000000)
PROJCRS["PRS_1992_Philippines_Zone_III",
  NoData Value=-9999
VRT File Size: 12K

File: la_union.vrt
---
Size is 18000, 16000
Pixel Size = (5.000000000000000,-5.000000000000000)
PROJCRS["PRS_1992_Philippines_Zone_III",
  NoData Value=-9999
VRT File Size: 8. 5K

... 
```

> **Note:** VRT files are very small (KB) because they only contain references to the source files, not the actual data. 

---

### Step 2.5: Convert VRT to GeoTIFF (Optional)

If you need standalone GeoTIFF files (not dependent on source . bil files):

#### Command

```bash
# Convert a single VRT to GeoTIFF with compression

gdal_translate \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    working/01_provincial_vrt/ilocos_sur.vrt \
    working/02_provincial_tif/ilocos_sur_5m.tif
```

#### Explanation (Each Flag)

```bash
gdal_translate \
    # GDAL utility to convert between raster formats
    # Can also be used to copy, subset, or modify rasters

    -of GTiff \
    # OUTPUT FORMAT: Specifies the output file format
    # GTiff = GeoTIFF (most common geospatial raster format)
    # Other options: PNG, JPEG, HFA (Erdas Imagine), etc.

    -co COMPRESS=LZW \
    # CREATION OPTION: Enable LZW compression
    # -co = Creation Option (format-specific settings)
    # COMPRESS options for GeoTIFF:
    #   NONE     - No compression (largest file)
    #   LZW      - Lossless, good compression ratio
    #   DEFLATE  - Lossless, slightly better than LZW
    #   PACKBITS - Lossless, fast but less compression
    #   JPEG     - Lossy (NOT for DEM data!)
    #   ZSTD     - Fast lossless (requires GDAL 2.3+)
    # For DEM data, always use lossless compression (LZW or DEFLATE)

    -co TILED=YES \
    # CREATION OPTION: Create tiled TIFF instead of stripped
    # Tiled TIFFs are faster for random access (zooming/panning)
    # Stripped TIFFs are faster for sequential reading
    # For large files and GIS use, TILED=YES is recommended

    -co BIGTIFF=YES \
    # CREATION OPTION: Enable BigTIFF format
    # Standard TIFF has 4GB file size limit
    # BigTIFF removes this limit (supports files >4GB)
    # Always use for large mosaics to avoid errors

    working/01_provincial_vrt/ilocos_sur.vrt \
    # INPUT: Source VRT file

    working/02_provincial_tif/ilocos_sur_5m.tif
    # OUTPUT: Destination GeoTIFF file
    # Naming convention: province_resolution. tif
```

#### Batch Convert All VRTs

```bash
# Convert all VRT files to GeoTIFF

for vrt_file in working/01_provincial_vrt/*.vrt; do
    
    # Extract province name (remove .vrt extension)
    province_name=$(basename "$vrt_file" . vrt)
    
    echo "Converting: $province_name"
    
    gdal_translate \
        -of GTiff \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        "$vrt_file" \
        "working/02_provincial_tif/${province_name}_5m.tif"
    
    echo "✓ Created: working/02_provincial_tif/${province_name}_5m.tif"
    echo ""

done | tee logs/tif_conversion.log
```

---

## Method B: Using gdal_merge.py

### When to Use gdal_merge.py

Use `gdal_merge. py` when you need:

- Direct GeoTIFF output (skip VRT step)
- More control over merging behavior
- Priority-based merging (first file takes priority in overlaps)

### Step 2.6: Merge Tiles with gdal_merge. py

#### Command

```bash
# Merge all tiles for Ilocos Sur directly to GeoTIFF

gdal_merge.py \
    -o working/02_provincial_tif/ilocos_sur_5m.tif \
    -of GTiff \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -n -9999 \
    -a_nodata -9999 \
    -init -9999 \
    raw_data/ilocos_sur/*.bil
```

#### Explanation (Each Flag)

```bash
gdal_merge.py \
    # Python script for merging rasters
    # Part of GDAL utilities
    # Reads all inputs and writes to single output

    -o working/02_provincial_tif/ilocos_sur_5m.tif \
    # OUTPUT: Destination file path
    # -o specifies the output file (required)

    -of GTiff \
    # OUTPUT FORMAT: GeoTIFF format
    # Same as gdal_translate -of option

    -co COMPRESS=LZW \
    # CREATION OPTION: LZW compression
    # Reduces file size without losing data

    -co TILED=YES \
    # CREATION OPTION: Tiled structure
    # Better for large files

    -co BIGTIFF=YES \
    # CREATION OPTION: BigTIFF support
    # Required for files >4GB

    -n -9999 \
    # INPUT NODATA: Value to treat as nodata in input files
    # Pixels with value -9999 are treated as "no data"
    # These pixels become transparent in the merge

    -a_nodata -9999 \
    # ASSIGN NODATA: Set nodata value in output file metadata
    # This writes the nodata value to the file header
    # GIS software will recognize this value as "no data"

    -init -9999 \
    # INITIALIZE: Value to initialize output raster
    # Output pixels are set to -9999 before merging
    # Any area not covered by input files will be -9999
    # This prevents random values in uncovered areas

    raw_data/ilocos_sur/*.bil
    # INPUT: Source files to merge
    # Wildcard expands to all .bil files
```

#### Complete Parameter Reference

| Flag | Description | Example |
|------|-------------|---------|
| `-o` | Output file path | `-o output.tif` |
| `-of` | Output format | `-of GTiff` |
| `-co` | Creation option | `-co COMPRESS=LZW` |
| `-n` | Input nodata value | `-n -9999` |
| `-a_nodata` | Assign output nodata | `-a_nodata -9999` |
| `-init` | Initialize output value | `-init -9999` |
| `-ul_lr` | Upper-left/lower-right bounds | `-ul_lr 100 50 110 40` |
| `-ps` | Pixel size | `-ps 5 5` |
| `-separate` | Separate bands | (flag only) |
| `-v` | Verbose output | (flag only) |
| `-pct` | Grab color table from first input | (flag only) |

---

### Step 2.7: Batch Merge All Provinces

#### Command

```bash
# Merge tiles for all provinces using gdal_merge. py

for province_dir in raw_data/*/; do
    
    # Extract province name
    province_name=$(basename "$province_dir")
    
    echo "============================================"
    echo "Merging: $province_name"
    echo "============================================"
    
    # Count input files
    file_count=$(find "$province_dir" -name "*.bil" | wc -l)
    echo "Input files: $file_count"
    
    # Merge tiles
    gdal_merge.py \
        -o "working/02_provincial_tif/${province_name}_5m.tif" \
        -of GTiff \
        -co COMPRESS=LZW \
        -co TILED=YES \
        -co BIGTIFF=YES \
        -n -9999 \
        -a_nodata -9999 \
        -init -9999 \
        "${province_dir}"*. bil
    
    # Get output file size
    output_size=$(ls -lh "working/02_provincial_tif/${province_name}_5m.tif" | awk '{print $5}')
    
    echo "Output file: working/02_provincial_tif/${province_name}_5m.tif"
    echo "Output size: $output_size"
    echo "✓ Merge complete"
    echo ""

done 2>&1 | tee logs/gdal_merge. log
```

#### Explanation

```bash
for province_dir in raw_data/*/; do
    # Loop through each province directory

    province_name=$(basename "$province_dir")
    # Extract province name

    file_count=$(find "$province_dir" -name "*.bil" | wc -l)
    # Count number of input files for logging

    gdal_merge.py \
        -o "working/02_provincial_tif/${province_name}_5m.tif" \
        ... 
    # Merge all . bil files for this province

    output_size=$(ls -lh "..." | awk '{print $5}')
    # Get file size of output for logging
    # ls -lh shows human-readable size
    # awk '{print $5}' extracts the size column

done 2>&1 | tee logs/gdal_merge.log
    # 2>&1 redirects stderr to stdout (captures all output)
    # tee saves to log file while displaying
```

---

### Step 2.8: Handling Overlapping Tiles

When tiles overlap, the **last file listed takes priority** in `gdal_merge. py`.

#### Priority Merge Example

```bash
# If tiles overlap and you want specific priority:
# List higher-priority tiles LAST

gdal_merge. py \
    -o output.tif \
    -of GTiff \
    -n -9999 \
    low_priority_tile.bil \
    medium_priority_tile. bil \
    high_priority_tile. bil
    # high_priority_tile. bil will "win" in overlap areas
```

#### Reverse Priority (First Takes Priority)

Use `gdalwarp` instead for first-takes-priority behavior:

```bash
# First file listed has highest priority
gdalwarp \
    -srcnodata -9999 \
    -dstnodata -9999 \
    high_priority_tile. bil \
    low_priority_tile. bil \
    output.tif
```

---

## Comparison: VRT vs gdal_merge.py

| Feature | VRT (gdalbuildvrt) | gdal_merge. py |
|---------|-------------------|---------------|
| **Speed** | ⚡ Instant | 🐢 Minutes to hours |
| **Disk Space** | 💾 KB | 💿 GB |
| **Data Copy** | No (references only) | Yes (full copy) |
| **Dependency** | Requires source files | Standalone file |
| **Editing** | Not possible | Can modify |
| **Priority** | First file wins | Last file wins |
| **Best For** | Intermediate steps | Final products |
| **Large Files** | No memory issues | May run out of memory |

### Decision Guide

```
Do you need a standalone file?  
├── YES → Use gdal_merge.py
└── NO  → Use VRT

Is the data >10GB?
├── YES → Use VRT first, then gdal_translate
└── NO  → Either method works

Need to modify pixels?
├── YES → Use gdal_merge.py (creates real file)
└── NO  → Use VRT (virtual reference)
```

---

## Checklist

Before proceeding to Phase 3, verify:

- [ ] VRT files created for all provinces (`working/01_provincial_vrt/`)
- [ ] GeoTIFF files created if needed (`working/02_provincial_tif/`)
- [ ] All files verified with gdalinfo
- [ ] No error messages in log files
- [ ] File sizes are reasonable

---

## Next Step

➡️ Continue to [[Phase-3-CRS-Standardization]]
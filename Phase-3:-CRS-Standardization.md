# Phase 3: CRS Standardization

> **Objective:** Reproject all provincial mosaics to WGS84 (EPSG:4326) for consistency and ISCE2 compatibility.

---

## Overview

### Why Standardize CRS? 

1. **Consistency:** All data in same coordinate system
2. **Compatibility:** WGS84 is required for ISCE2 processing
3. **Accuracy:** Prevents misalignment when merging provinces
4. **Portability:** WGS84 is universally recognized

### Current vs Target CRS

| Province | Current CRS | Target CRS |
|----------|-------------|------------|
| Ilocos Sur | ESRI:102457 (PRS 1992 UTM 51N) | EPSG:4326 (WGS84) |
| La Union | ESRI:102457 (PRS 1992 UTM 51N) | EPSG:4326 (WGS84) |
| Pangasinan | ESRI:102457/102458 (Mixed) | EPSG:4326 (WGS84) |

---

## Step 3.1: Verify Current CRS

### Command

```bash
# Check CRS of all provincial mosaics before reprojection

echo "Current CRS of Provincial Mosaics"
echo "=================================="
echo ""

for tif_file in working/02_provincial_tif/*.tif; do
    
    # Get file name
    file_name=$(basename "$tif_file")
    
    # Extract CRS information
    crs_info=$(gdalinfo "$tif_file" | grep -E "PROJCRS|GEOGCRS|ESRI|EPSG" | head -2)
    
    echo "File: $file_name"
    echo "CRS:  $crs_info"
    echo ""

done | tee logs/crs_before_reprojection. log
```

### Explanation

```bash
gdalinfo "$tif_file" | grep -E "PROJCRS|GEOGCRS|ESRI|EPSG" | head -2
    # gdalinfo: Get raster metadata
    # grep -E: Search for patterns (Extended regex)
    # PROJCRS: Projected coordinate system
    # GEOGCRS: Geographic coordinate system
    # ESRI|EPSG: Common CRS identifiers
    # head -2: Show only first 2 matching lines
```

### Expected Output

```
Current CRS of Provincial Mosaics
==================================

File: ilocos_sur_5m.tif
CRS:  PROJCRS["PRS_1992_Philippines_Zone_III",
          ID["ESRI",102457]]

File: la_union_5m.tif
CRS:  PROJCRS["PRS_1992_Philippines_Zone_III",
          ID["ESRI",102457]]
```

---

## Step 3.2: Reproject Single Province

### Command

```bash
# Reproject Ilocos Sur from PRS 1992 to WGS84

gdalwarp \
    -s_srs ESRI:102457 \
    -t_srs EPSG:4326 \
    -r bilinear \
    -tr 0.0000449 0.0000449 \
    -srcnodata -9999 \
    -dstnodata -9999 \
    -co COMPRESS=LZW \
    -co TILED=YES \
    -co BIGTIFF=YES \
    -overwrite \
    working/02_provincial_tif/ilocos_sur_5m. tif \
    working/03_provincial_wgs84/ilocos_sur_5m_wgs84.tif
```

### Explanation (Each Flag)

```bash
gdalwarp \
    # GDALWARP: GDAL utility for reprojection and warping
    # Most powerful GDAL tool for coordinate transformations
    # Can reproject, resample, mosaic, and clip in one command

    -s_srs ESRI:102457 \
    # SOURCE SRS (Spatial Reference System)
    # -s_srs specifies the CRS of the INPUT file
    # ESRI:102457 = PRS 1992 Philippines Zone III (UTM 51N)
    # 
    # Common codes:
    #   ESRI:102457 - PRS 1992 Zone III
    #   ESRI:102458 - PRS 1992 Zone IV
    #   EPSG:32651  - WGS 84 / UTM Zone 51N
    #   EPSG:32652  - WGS 84 / UTM Zone 52N
    #
    # Note: Usually auto-detected from file, but specifying ensures accuracy

    -t_srs EPSG:4326 \
    # TARGET SRS (Spatial Reference System)
    # -t_srs specifies the CRS for the OUTPUT file
    # EPSG:4326 = WGS 84 (Geographic - Lat/Lon)
    #
    # This is the standard CRS for:
    #   - GPS coordinates
    #   - Web mapping (Google Maps, etc.)
    #   - ISCE2 processing
    #   - Global datasets (SRTM, etc.)
    #
    # Coordinates will change from meters to degrees:
    #   Before: X=500000, Y=1850000 (meters)
    #   After:  Lon=120.5, Lat=16.75 (degrees)

    -r bilinear \
    # RESAMPLING METHOD
    # When reprojecting, pixels must be recalculated
    # Different methods have different characteristics:
    #
    #   near       - Nearest neighbor
    #                ⚡ Fastest
    #                ❌ Blocky appearance
    #                ✓  Preserves exact values (categorical data)
    #                ❌ NOT for DEM (creates stair-step artifacts)
    #
    #   bilinear   - Bilinear interpolation (4 neighbors)
    #                ⚡ Fast
    #                ✓  Smooth results
    #                ✓  RECOMMENDED for DEM
    #                ✓  Good balance of speed and quality
    #
    #   cubic      - Cubic convolution (16 neighbors)
    #                🐢 Slower
    #                ✓  Smoother than bilinear
    #                ✓  Good for DEM
    #                ⚠  May overshoot values slightly
    #
    #   cubicspline - Cubic spline (16 neighbors)
    #                🐢 Slower
    #                ✓  Smoothest
    #                ⚠  May create artifacts at edges
    #
    #   lanczos    - Lanczos windowed sinc (36 neighbors)
    #                🐌 Slowest
    #                ✓  Highest quality
    #                ✓  Best for downsampling
    #                ⚠  Computationally expensive
    #
    #   average    - Average of all contributing pixels
    #                🐢 Slower
    #                ✓  Good for statistics preservation
    #                ✓  Good for downsampling
    #
    # For DEM data: Use bilinear or cubic

    -tr 0.0000449 0.0000449 \
    # TARGET RESOLUTION in output CRS units
    # -tr xres yres (both positive)
    #
    # Since output is EPSG:4326 (degrees), resolution is in degrees
    # Conversion: 5 meters ≈ 0.0000449 degrees at this latitude
    #
    # Calculation:
    #   1 degree ≈ 111,320 meters (at equator)
    #   5 meters / 111,320 ≈ 0.0000449 degrees
    #
    # Note: This is approximate; actual resolution varies with latitude
    #
    # Alternative: Omit -tr to let GDAL calculate automatically
    # GDAL will preserve approximate ground resolution

    -srcnodata -9999 \
    # SOURCE NODATA VALUE
    # Value in INPUT file that represents "no data"
    # Pixels with this value will be treated as transparent
    # They won't contribute to output pixel calculations

    -dstnodata -9999 \
    # DESTINATION NODATA VALUE
    # Value to use in OUTPUT file for "no data" pixels
    # Should match -srcnodata for consistency
    # This value is written to output file metadata

    -co COMPRESS=LZW \
    # CREATION OPTION: Compression algorithm
    # LZW = Lempel-Ziv-Welch (lossless compression)
    # Reduces file size by ~50-70% without data loss

    -co TILED=YES \
    # CREATION OPTION: Create tiled TIFF
    # Tiles = 256x256 pixel blocks (default)
    # Faster for GIS viewing (random access)

    -co BIGTIFF=YES \
    # CREATION OPTION: BigTIFF format
    # Supports files larger than 4GB
    # Always use for large mosaics

    -overwrite \
    # OVERWRITE existing output file
    # Without this, GDAL errors if file exists

    working/02_provincial_tif/ilocos_sur_5m.tif \
    
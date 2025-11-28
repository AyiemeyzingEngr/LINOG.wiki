# Phase 1: Data Preparation

> **Objective:** Inspect, inventory, and understand the source DEM data before processing.

---

## Overview

Before any processing, we need to:

1. Copy data from source media
2. Create an inventory of all files
3. Inspect metadata to understand data properties
4. Identify any potential issues (different CRS, missing files, etc.)

---

## Step 1. 1: Copy Data from Source

### Command

```bash
# Copy all data from thumb drive to working directory
# Adjust the source path based on your system

cp -rv /media/usb/IfSAR_Data/* ~/DEM_Processing/raw_data/
```

### Explanation

| Component | Description |
|-----------|-------------|
| `cp` | Copy command |
| `-r` | Recursive - copies directories and their contents |
| `-v` | Verbose - shows files being copied |
| `/media/usb/IfSAR_Data/*` | Source path (adjust for your system) |
| `~/DEM_Processing/raw_data/` | Destination directory |

### Expected Output

```
'/media/usb/IfSAR_Data/ilocos_sur/tile_001.bil' -> '/home/user/DEM_Processing/raw_data/ilocos_sur/tile_001.bil'
'/media/usb/IfSAR_Data/ilocos_sur/tile_001.hdr' -> '/home/user/DEM_Processing/raw_data/ilocos_sur/tile_001.hdr'
... 
```

---

## Step 1. 2: Create File Inventory

### Command

```bash
# Navigate to working directory
cd ~/DEM_Processing

# Find all . bil files and save to inventory file
# This creates a complete list of all DEM tiles

find raw_data/ -name "*.bil" -type f | sort > logs/bil_inventory.txt
```

### Explanation

| Component | Description |
|-----------|-------------|
| `find` | Search for files in directory tree |
| `raw_data/` | Starting directory for search |
| `-name "*.bil"` | Match files ending with .bil |
| `-type f` | Only find files (not directories) |
| `\| sort` | Pipe output to sort alphabetically |
| `> logs/bil_inventory.txt` | Redirect output to file |

### View Inventory

```bash
# Display the inventory file
cat logs/bil_inventory. txt

# Count total number of . bil files
wc -l logs/bil_inventory.txt
```

### Expected Output

```
raw_data/ilocos_sur/tile_001.bil
raw_data/ilocos_sur/tile_002.bil
raw_data/ilocos_sur/tile_003.bil
...
raw_data/la_union/tile_001.bil
raw_data/la_union/tile_002.bil
... 
```

---

## Step 1.3: Count Files per Province

### Command

```bash
# Loop through each province directory and count . bil files
# This helps verify data completeness

for province_dir in raw_data/*/; do
    # basename extracts directory name from full path
    province_name=$(basename "$province_dir")
    
    # Count .bil files in this province
    file_count=$(find "$province_dir" -name "*.bil" -type f | wc -l)
    
    # Print result
    echo "$province_name: $file_count tiles"
done | tee logs/file_counts.txt
```

### Explanation

| Component | Description |
|-----------|-------------|
| `for province_dir in raw_data/*/` | Loop through all subdirectories |
| `do ...  done` | Loop body |
| `basename "$province_dir"` | Extract directory name only |
| `$(...)` | Command substitution - captures output |
| `wc -l` | Count lines (number of files) |
| `echo` | Print to screen |
| `\| tee logs/file_counts. txt` | Display AND save to file |

### Expected Output

```
ilocos_sur: 24 tiles
la_union: 18 tiles
pangasinan: 32 tiles
benguet: 28 tiles
... 
```

---

## Step 1. 4: Inspect Single File (Detailed)

### Command

```bash
# Get detailed metadata for one sample file
# This helps understand data format and properties

gdalinfo raw_data/ilocos_sur/tile_001.bil
```

### Explanation

| Component | Description |
|-----------|-------------|
| `gdalinfo` | GDAL utility to display raster information |
| `raw_data/ilocos_sur/tile_001.bil` | Path to the file to inspect |

### Expected Output

```
Driver: EHdr/ESRI . hdr Labelled
Files: raw_data/ilocos_sur/tile_001.bil
       raw_data/ilocos_sur/tile_001.hdr
Size is 2000, 2000
Coordinate System is:
PROJCRS["PRS_1992_Philippines_Zone_III",
    BASEGEOGCRS["PRS 1992",
        DATUM["Philippine Reference System 1992",
            ELLIPSOID["Clarke 1866",6378206.4,294.978698213898,
                LENGTHUNIT["metre",1]]],
        PRIMEM["Greenwich",0,
            ANGLEUNIT["degree",0.0174532925199433]],
        ID["EPSG",4683]],
    CONVERSION["Philippines zone III",
        METHOD["Transverse Mercator",
            ID["EPSG",9807]],
        PARAMETER["Latitude of natural origin",0,
            ANGLEUNIT["degree",0. 0174532925199433],
            ID["EPSG",8801]],
        PARAMETER["Longitude of natural origin",121,
            ANGLEUNIT["degree",0.0174532925199433],
            ID["EPSG",8802]],
        PARAMETER["Scale factor at natural origin",0.99995,
            SCALEUNIT["unity",1],
            ID["EPSG",8805]],
        PARAMETER["False easting",500000,
            LENGTHUNIT["metre",1],
            ID["EPSG",8806]],
        PARAMETER["False northing",0,
            LENGTHUNIT["metre",1],
            ID["EPSG",8807]]],
    CS[Cartesian,2],
        AXIS["easting",east,
            ORDER[1],
            LENGTHUNIT["metre",1]],
        AXIS["northing",north,
            ORDER[2],
            LENGTHUNIT["metre",1]],
    ID["ESRI",102457]]
Data axis to CRS axis mapping: 1,2
Origin = (500000.000000000000000,1850000.000000000000000)
Pixel Size = (5. 000000000000000,-5.000000000000000)
Corner Coordinates:
Upper Left  (  500000. 000, 1850000. 000) (120d30' 0. 00"E, 16d44'15.00"N)
Lower Left  (  500000.000, 1840000.000) (120d30' 0.00"E, 16d38'50.00"N)
Upper Right (  510000.000, 1850000.000) (120d35'25.00"E, 16d44'15.00"N)
Lower Right (  510000.000, 1840000.000) (120d35'25. 00"E, 16d38'50.00"N)
Center      (  505000.000, 1845000.000) (120d32'42.50"E, 16d41'32.50"N)
Band 1 Block=2000x1 Type=Float32, ColorInterp=Undefined
  NoData Value=-9999
```

### Key Properties to Note

| Property | Value | Meaning |
|----------|-------|---------|
| **Driver** | EHdr/ESRI . hdr Labelled | File format (BIL with HDR) |
| **Size** | 2000, 2000 | Image dimensions (pixels) |
| **CRS** | ESRI:102457 | PRS 1992 UTM Zone 51N |
| **Pixel Size** | (5.0, -5.0) | 5 meter resolution |
| **Data Type** | Float32 | 32-bit floating point |
| **NoData Value** | -9999 | Value representing missing data |

---

## Step 1.5: Inspect All Files (Summary)

### Command

```bash
# Loop through all provinces and extract key metadata
# Creates a summary report for all data

for province_dir in raw_data/*/; do
    province_name=$(basename "$province_dir")
    
    echo "======================================"
    echo "PROVINCE: $province_name"
    echo "======================================"
    
    # Get first . bil file in this province
    first_file=$(find "$province_dir" -name "*.bil" -type f | head -1)
    
    if [ -n "$first_file" ]; then
        echo "Sample file: $(basename $first_file)"
        echo ""
        
        # Extract key metadata using grep
        gdalinfo "$first_file" | grep -E "Size is|PROJCRS|ESRI|EPSG|Pixel Size|NoData|Type="
        
        echo ""
    else
        echo "WARNING: No .bil files found!"
        echo ""
    fi
done | tee logs/metadata_summary.txt
```

### Explanation

| Component | Description |
|-----------|-------------|
| `head -1` | Get only the first file |
| `[ -n "$first_file" ]` | Check if variable is not empty |
| `grep -E` | Extended grep with regex support |
| `"Size is\|PROJCRS\|..."` | Match any of these patterns |
| `tee logs/metadata_summary. txt` | Display AND save output |

### Expected Output

```
======================================
PROVINCE: ilocos_sur
======================================
Sample file: tile_001. bil

Size is 2000, 2000
PROJCRS["PRS_1992_Philippines_Zone_III",
    ID["ESRI",102457]]
Pixel Size = (5.000000000000000,-5.000000000000000)
  NoData Value=-9999
Band 1 Block=2000x1 Type=Float32, ColorInterp=Undefined

======================================
PROVINCE: la_union
======================================
Sample file: tile_001. bil

Size is 2000, 2000
PROJCRS["PRS_1992_Philippines_Zone_III",
    ID["ESRI",102457]]
Pixel Size = (5.000000000000000,-5.000000000000000)
  NoData Value=-9999
Band 1 Block=2000x1 Type=Float32, ColorInterp=Undefined

... 
```

---

## Step 1. 6: Check for CRS Consistency

### Command

```bash
# Extract CRS information from all files
# This identifies if files have different coordinate systems

echo "Checking CRS consistency across all files..."
echo ""

for province_dir in raw_data/*/; do
    province_name=$(basename "$province_dir")
    
    # Get unique CRS codes for this province
    echo "Province: $province_name"
    
    for bil_file in "$province_dir"*. bil; do
        if [ -f "$bil_file" ]; then
            gdalinfo "$bil_file" 2>/dev/null | grep -E "ESRI|EPSG" | head -1
        fi
    done | sort | uniq -c
    
    echo ""
done | tee logs/crs_check.txt
```

### Explanation

| Component | Description |
|-----------|-------------|
| `2>/dev/null` | Suppress error messages |
| `sort` | Sort lines alphabetically |
| `uniq -c` | Count unique occurrences |

### Expected Output (Good - All Same CRS)

```
Province: ilocos_sur
     24     ID["ESRI",102457]]

Province: la_union
     18     ID["ESRI",102457]]
```

### Expected Output (Problem - Different CRS)

```
Province: pangasinan
     20     ID["ESRI",102457]]
     12     ID["ESRI",102458]]    <-- Different zone! 
```

> ⚠️ **If different CRS are found:** You'll need to reproject all files to the same CRS before merging.  See [[Phase-3-CRS-Standardization]].

---

## Step 1.7: Check for Missing Header Files

### Command

```bash
# BIL files require . hdr header files
# This checks if all .bil files have corresponding .hdr files

echo "Checking for missing .hdr files..."
echo ""

missing_count=0

for bil_file in $(find raw_data/ -name "*.bil" -type f); do
    # Replace .bil extension with .hdr
    hdr_file="${bil_file%.bil}.hdr"
    
    # Check if .hdr file exists
    if [ ! -f "$hdr_file" ]; then
        echo "MISSING: $hdr_file"
        ((missing_count++))
    fi
done

echo ""
echo "Total missing . hdr files: $missing_count"

if [ $missing_count -eq 0 ]; then
    echo "✓ All .bil files have corresponding .hdr files"
else
    echo "✗ WARNING: Some header files are missing!"
fi
```

### Explanation

| Component | Description |
|-----------|-------------|
| `${bil_file%.bil}.hdr` | Replace .bil extension with . hdr |
| `[ ! -f "$hdr_file" ]` | Check if file does NOT exist |
| `((missing_count++))` | Increment counter |

---

## Step 1.8: Generate Statistics for Sample File

### Command

```bash
# Compute statistics (min, max, mean, stddev) for a sample file
# The -stats flag forces computation of statistics

gdalinfo -stats raw_data/ilocos_sur/tile_001. bil
```

### Explanation

| Component | Description |
|-----------|-------------|
| `gdalinfo` | GDAL info utility |
| `-stats` | Compute and display statistics |

### Expected Output (Statistics Section)

```
Band 1 Block=2000x1 Type=Float32, ColorInterp=Undefined
  Minimum=0.000, Maximum=1245.670, Mean=156.234, StdDev=89.456
  NoData Value=-9999
  Metadata:
    STATISTICS_MAXIMUM=1245.67
    STATISTICS_MEAN=156. 234
    STATISTICS_MINIMUM=0
    STATISTICS_STDDEV=89. 456
    STATISTICS_VALID_PERCENT=98.5
```

### Key Statistics to Note

| Statistic | Description | Expected Range |
|-----------|-------------|----------------|
| **Minimum** | Lowest elevation value | 0 m (sea level) |
| **Maximum** | Highest elevation value | Varies by region |
| **Mean** | Average elevation | Varies by region |
| **StdDev** | Standard deviation | Indicates terrain variability |
| **Valid Percent** | Percentage of non-nodata pixels | Should be >95% |

---

## Step 1. 9: Create Data Preparation Report

### Command

```bash
# Generate a complete data preparation report

cat << 'EOF' > logs/data_preparation_report.md
# Data Preparation Report

## Date
$(date)

## File Inventory
- Total .bil files: $(find raw_data/ -name "*.bil" | wc -l)
- Total provinces: $(ls -d raw_data/*/ | wc -l)

## Files per Province
$(cat logs/file_counts.txt)

## CRS Summary
$(cat logs/crs_check. txt)

## Sample Metadata
$(gdalinfo raw_data/ilocos_sur/tile_001.bil | head -50)

## Data Quality Check
- Missing header files: $(find raw_data/ -name "*.bil" -exec sh -c 'test !  -f "${1%. bil}.hdr" && echo "$1"' _ {} \; | wc -l)
- Files checked: ✓

## Status
- Data preparation: COMPLETE
- Ready for Phase 2: YES
EOF

echo "Report saved to: logs/data_preparation_report.md"
```

---

## Checklist

Before proceeding to Phase 2, verify:

- [ ] All data copied from source media
- [ ] File inventory created (`logs/bil_inventory.txt`)
- [ ] File counts recorded (`logs/file_counts.txt`)
- [ ] Metadata inspected (`logs/metadata_summary. txt`)
- [ ] CRS consistency checked (`logs/crs_check.txt`)
- [ ] All .hdr header files present
- [ ] No obvious data quality issues

---

## Next Step

➡️ Continue to [[Phase-2-Provincial-Stitching]]
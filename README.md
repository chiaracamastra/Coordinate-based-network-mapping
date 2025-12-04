# Common Voxels Extraction (FSL Pipeline)

This repository provides a Bash script to compute **voxels shared across multiple thresholded T-maps** using FSL.  
The workflow is useful for identifying consistent regions across several statistical images (e.g., group-level functional maps, lesion overlap, meta-analytic maps).
the script performs the following steps:

1. **Threshold each map at T ≥ 7**
2. **Binarize** each thresholded map  
3. **Compute a voxel-wise cumulative sum** across all binary maps  
4. **Extract voxels common to all maps** (intersection) by thresholding sum_map at `N`, the number of input maps

---

## Output Files

- `*_desc-T_funcmap.nii_bin.nii.gz` – thresholded and binarized maps  
- `sum_map.nii.gz` – voxel-wise sum of all binary maps  
- `common_voxels.nii.gz` – **final mask of voxels present in all maps**

---

## Requirements

- **FSL** (https://fsl.fmrib.ox.ac.uk)
- Bash (Linux/macOS)

Ensure that `fslmaths` is available in your PATH.

Whole-Slide Nuclei Segmentation Pipeline using InstanSeg

This repository contains a patch-based whole-slide image (WSI) nuclei segmentation pipeline built using OpenSlide and InstanSeg.
The pipeline performs nuclei instance segmentation at patch level and merges results into a global WSI-level mask, with visualization support.

📌 Key Idea

InstanSeg is a cell-scale / nuclei-scale segmentation model, not a WSI-scale model.
Therefore, the WSI is processed by:

WSI → tissue-aware patch extraction → InstanSeg inference → global merging → WSI visualization

⚙️ Dependencies

Install required packages:

pip install openslide-python, instanseg, opencv-python, tqdm ,scikit-image, matplotlib & numpy

✅ Important:
You are free to replace the example file with your own .svs whole-slide image.
Just update the file path when loading the slide:

slide = openslide.OpenSlide("path/to/your_own_slide.svs")

🧬 Pipeline Overview
Step 1 — Load WSI & Metadata

Load the WSI using OpenSlide

Extract:

Level count

Full-resolution dimensions

Microns-per-pixel (MPP)

This MPP value is mandatory for InstanSeg.

Step 2 — Single Patch Sanity Check

Extract one patch from a known tissue location

Convert RGBA → RGB → NumPy

Verify:

Shape (H, W, 3)

uint8 dtype

Purpose: confirm patch extraction is correct before scaling.

Step 3 — Initialize InstanSeg

Use the brightfield nuclei model

Set device (cuda or cpu)

Set verbosity for logging

Step 4 — Single-Patch InstanSeg Test

Run eval_small_image(...) on one patch

Confirm:

Output shape [1, 1, H, W]

Instance IDs (0 = background)

This validates:

Pixel size

Patch scale

Model compatibility

Step 5 — Patch Coordinate Generation

Generate a grid of (x, y) coordinates over the WSI

Optionally use tissue detection to skip background patches

Patch size and stride can include overlap

Step 6 — Global Canvas Initialization

Create a global instance mask:

global_mask = np.zeros((H, W), dtype=np.int32)


Initialize a global instance ID counter

Step 7 — Main Patch Processing Loop

For each patch coordinate:

Extract RGB patch from WSI

Run InstanSeg inference

Convert labels tensor to NumPy:

patch_labels = labels[0, 0].cpu().numpy()


Merge patch instances into the global mask using IoU-based matching

This prevents duplicate nuclei across overlapping patches.

Step 8 — Patch-Level Quality Control (Optional)

Draw instance contours on patch images

Save overlays for inspection

Step 9 — Downsample Global Mask

Resize global mask to thumbnail resolution

Enables whole-slide visualization

Step 10 — Whole-Slide Visualization

Overlay nuclei contours on downsampled WSI

Inspect global nuclei distribution

📊 Outputs

Global nuclei instance mask (full resolution)

Patch-level overlay images (QC)

Whole-slide downsampled overlay

Total nuclei count


✅ Summary

This pipeline demonstrates a correct, scalable, and research-grade integration of InstanSeg with whole-slide images, while allowing users to run the workflow on their own SVS files.



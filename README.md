# What Does PraNet Look At? Perturbation-Based Interpretability of Polyp Segmentation

DS 4440 Final Project · Yung-Chi Hung · Northeastern University, Fall 2026

## Overview
PraNet is a polyp segmentation model that reaches a mean Dice of about 0.90 on
standard benchmarks. This project asks what it relies on: the polyp itself, or
the tissue around it. I blur, darken, or cover the polyp, the background, or
the whole image, and measure the change in Dice on the Kvasir-SEG (100 images)
and CVC-ClinicDB (62 images) test sets.

## Key results (Kvasir-SEG / CVC-ClinicDB)
- Baseline reproduced: mean Dice 0.899 / 0.905 (paper: 0.898 / 0.899)
- Editing the polyp hurt more than editing the background. For example,
  covering the polyp changed Dice by -0.25 / -0.41, vs. -0.01 / -0.07 for the background.
- Darkening only the polyp lowered Dice by 0.21 / 0.44, while darkening the
  whole image had no significant effect.
- Edits shaped like the polyp can give away its outline: a polyp covered with
  a flat color was still segmented with Dice 0.97.

## How to reproduce
1. Download `TestDataset.zip` and `PraNet-19.pth` from the PraNet repository:
   https://github.com/DengPingFan/PraNet
2. Put them in a Google Drive folder:
   - `data/TestDataset.zip`
   - `weights/PraNet-19.pth`
3. Open `ds_4440_Final_Project.ipynb` in Google Colab, set `ROOT` in the first
   cell to your folder, choose a T4 GPU (Runtime → Change runtime type), and
   run all cells.

The datasets and model weights are not included in this repository; they
belong to their original authors.

## Files
- `ds_4440_Final_Project.ipynb`: the full pipeline (baseline, experiments, statistics, figures)
- `results/baseline_*.csv`: per-image Dice on the unedited test images
- `results/blur_fixed.csv`, `brightness.csv`, `occlusion.csv`: per-image Dice
  for each edit, region, and strength
- `results/blur.csv`: early blur version without the margin fix (discussed in Section 3.4 of the report)
- `results/stats_summary.csv`: Wilcoxon tests (Bonferroni-corrected) and size correlations
- `results/occlusion_zones.csv`, `occlusion_maps.png`: sliding-patch occlusion results
- `results/*.png`: figures used in the report

## References
- Fan et al. (2020). PraNet: Parallel Reverse Attention Network for Polyp Segmentation. MICCAI.
- Jha et al. (2020). Kvasir-SEG: A Segmented Polyp Dataset. MMM.
- Bernal et al. (2015). WM-DOVA maps for accurate polyp highlighting in colonoscopy. CMIG.
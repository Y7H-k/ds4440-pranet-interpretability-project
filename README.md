# ds4440-pranet-interpretability-project

Perturbation-based interpretability of PraNet polyp segmentation (DS 4440 final project).

We take the pretrained [PraNet](https://github.com/DengPingFan/PraNet) model, edit one part of each colonoscopy test image (the polyp, the background, or the whole image), and measure how the segmentation quality (Dice score) changes. If editing a region makes Dice drop, the model relies on information in that region.

## Repository contents

```
ds_4440_Final_Project.ipynb   # full pipeline (Google Colab)
results/                      # every CSV and figure the notebook produces
```

## Setup

The notebook runs in Google Colab and expects this layout in Google Drive:

```
MyDrive/ds4440-Final-Project/
├── data/TestDataset.zip      # PraNet test set (Kvasir, CVC-ClinicDB, ...)
├── weights/PraNet-19.pth     # pretrained PraNet weights
└── results/                  # created by the notebook
```

The test set and weights come from the [PraNet repository](https://github.com/DengPingFan/PraNet). The notebook clones PraNet's code into Colab to rebuild the network, then runs top to bottom. A GPU runtime is recommended.

## Method

1. **Baseline.** Run PraNet the same way its own test script does: resize to 352×352, normalize, predict, resize back, threshold at 0.5. Score each image with Dice against the ground-truth mask.
2. **Region perturbations.** For every test image, edit one region at several strengths and re-score:
   - **polyp:** pixels inside the ground-truth mask
   - **background:** everything outside the mask, leaving a 3% untouched ring around the polyp edge
   - **whole:** the entire image

   | Perturbation | Strengths |
   |---|---|
   | Gaussian blur (radius as fraction of image width) | 0, 0.005, 0.01, 0.02, 0.04 |
   | Brightness factor (1.0 = original) | 0.3, 0.6, 1.0, 1.4, 1.8 |
   | Occlusion with the image's mean color (opacity) | 0, 0.25, 0.5, 0.75, 1.0 |

3. **Sliding-patch occlusion maps.** Slide a mean-colored square (15% of image size, 7.5% stride) across selected images and record the Dice drop at each location. Average the drop inside the polyp, in a ring around it, and in the far background.
4. **Statistics.** Wilcoxon signed-rank test of each condition against the unedited baseline (paired per image), with Bonferroni correction across all tests. Spearman correlation between polyp size and Dice change.
5. **Out-of-distribution check.** Feed PraNet a photo of a cat.

## Results

**Baseline Dice:** Kvasir 0.899 (100 images), CVC-ClinicDB 0.905 (62 images).

Mean Dice change from baseline at the strongest settings (* = significant after Bonferroni correction, p < 0.05):

| Perturbation | Dataset | Polyp | Background | Whole |
|---|---|---|---|---|
| Blur 0.04 | Kvasir | −0.130* | +0.036 | −0.770* |
| Blur 0.04 | CVC-ClinicDB | −0.103* | +0.018 | −0.817* |
| Darken 0.3 | Kvasir | −0.208* | −0.045* | −0.011 |
| Darken 0.3 | CVC-ClinicDB | −0.437* | −0.090* | −0.014 |
| Occlude 1.0 | Kvasir | −0.255* | −0.011 | −0.823* |
| Occlude 1.0 | CVC-ClinicDB | −0.410* | −0.068* | −0.851* |

Takeaways:

- **PraNet relies mostly on the polyp itself.** Editing the polyp hurts significantly under every perturbation. Editing the background hurts much less, and blurring it slightly *helps*, probably because a blurry background makes the sharp polyp stand out.
- **Local contrast matters more than absolute brightness.** Darkening the whole image barely changes Dice, but darkening only the polyp drops it sharply (−0.44 on CVC-ClinicDB).
- **Context near the edge matters, far context does not.** In the occlusion maps, covering the ring just around the polyp costs Dice, while covering the far background costs almost nothing. Small polyps are the most sensitive.
- **PraNet does not know when an image is out of scope.** On a photo of a cat it reaches full confidence and labels about 60% of the image as polyp.

## Results files

| File | Contents |
|---|---|
| `baseline_Kvasir.csv`, `baseline_CVC-ClinicDB.csv` | Per-image baseline Dice |
| `blur_fixed.csv` / `.png` | Blur experiment (radius as fraction of width); used in the analysis |
| `blur.csv` / `.png` | Earlier blur run with fixed pixel radii (0–20 px), superseded by `blur_fixed` |
| `brightness.csv` / `.png` | Brightness experiment |
| `occlusion.csv` / `.png` | Region occlusion experiment |
| `occlusion_maps.png`, `occlusion_zones.csv` | Sliding-patch heatmaps and mean Dice drop per zone |
| `stats_summary.csv` | Wilcoxon tests, Bonferroni-adjusted p-values, size correlations for every condition |
| `qualitative_examples.png` | Example images and predictions under selected perturbations |
| `polyp_vs_background.png` | Polyp vs. background Dice change, used in the presentation |
| `cat_test.png` | PraNet's prediction on a cat photo |

## Acknowledgments

PraNet: Fan et al., "PraNet: Parallel Reverse Attention Network for Polyp Segmentation," MICCAI 2020.

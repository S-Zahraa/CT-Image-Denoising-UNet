# Low-Dose CT Image Denoising with a Patch-Based U-Net

Denoising of simulated low-dose CT slices with a U-Net trained on 64×64 overlapping patches, with full-image reconstruction by overlap averaging.

## Dataset
- CT Medical Images (Kaggle: kmader/siim-medical-images, from The Cancer Imaging Archive). 100 TIFF slices, 512×512. 
- Split by image: 80 train / 10 val / 10 test.
- Images are not included in this repo; the notebook downloads them with kagglehub.

## Method
- Min-max normalization; additive Gaussian noise (σ = 0.05), regenerated each epoch during training; random horizontal flips.
- U-Net (3 levels), loss = MSE + 0.5 × (1 − SSIM), Adam, early stopping on validation loss (best weights restored).

## Results (10 held-out test images)
| Metric | Before (Noisy) | After (Denoised) | Improvement |
|---|---|---|---|
| PSNR (dB) | 27.01 | 39.06 | +12.05 dB |
| SSIM | 0.44 | 0.94 | +0.50 |

![example](results/example_denoising.png)

![curves](results/loss_curve.png)

## Limitations
- Noise is simulated Gaussian noise added in the image domain, not real low-dose
  CT noise (which comes from the projection data and is correlated).
- Small dataset and test set (10 images), one noise level, one run.
- Slices may come from the same patient across splits.
- Some fine texture is smoothed out. No comparison with classical filters yet.

## Future work
- Poisson noise in the sinogram domain,
- Dose-shift evaluation,
- Classical baselines (Gaussian, median, non-local means),
- Multiple seeds.

## Author
- Biomedical Engineering & CS Graduate               
- Focused on AI in Healthcare & Medical Imaging

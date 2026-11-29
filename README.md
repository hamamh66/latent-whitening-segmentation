# Instance-Adaptive Whitening of a Bottleneck Gate in 3D MRI Segmentation

Code and results for a two-stage study of **second-order conditioning of a bottleneck gate** in 3D U-Net and 3D ResUNet models, evaluated for robustness to noise and blur on the Medical Segmentation Decathlon Hippocampus task.

A gate at the bottleneck rescales feature channels according to a normalized copy of the features. The study compares gates whose normalization uses increasing amounts of the per-volume channel covariance, all under one trace-relative shrinkage convention:

| Arm | Gate input | Second-order information |
|---|---|---|
| `base` | no gate | none |
| `scalar` | centred features divided by the root mean channel variance | trace |
| `std` | channel-wise standardization | diagonal |
| `half` | Cholesky whitening with off-diagonal terms scaled by 0.5 | diagonal and half of the covariances |
| `chol` | Cholesky whitening | full covariance |
| `volreg` | no gate; log-volume variance penalty (ResUNet only) | loss term |

## Main findings of the confirmatory stage

Ten seeds, two backbones, 110 training runs, 52 held-out test cases, identical corruptions for every model.

- Under severe Gaussian blur (sigma = 1.5 voxels) the Cholesky gate raises Dice over the ungated network by 17.7 to 40.8 points and lowers the missed-structure rate by 9.8 to 26.2 percentage points. A diagonal gate obtains most of this gain.
- Under Gaussian noise (sigma = 0.15) the Cholesky gate exceeds the scalar gate by 5.9 to 10.4 Dice points in three of four backbone-structure cells.
- The Cholesky gate is about half a Dice point below the ungated network on clean volumes; the scalar and diagonal gates are not.
- The benefit depends on estimating the whitening operator from the test volume: with the operator of the clean volume applied to blurred features, the missed-structure rate rises by 39 to 50 points.
- Two test-time operators that bound the condition number of the factorized matrix (shrinkage towards the identity, or towards the training-population covariance) do not improve segmentation; the population-anchored one lowers Dice under blur.

## Repository contents

| Path | Content |
|---|---|
| `Cholesky_Whitening_Confirmatory.ipynb` | Complete confirmatory benchmark: data download and pre-processing, frozen split, corruptions, models, training with early stopping, evaluation, statistics, figures and tables |
| `confirmatory/config.json`, `confirmatory/manifest.csv` | Configuration and train/validation/test assignment of every case |
| `confirmatory/runs/` | Per-volume metrics and training summary of each of the 110 runs |
| `confirmatory/effects.csv` | Paired effects for every comparison, scenario, structure and backbone, with crossed-bootstrap intervals and Holm-adjusted p values |
| `confirmatory/summary_by_method.csv` | Mean Dice, missed-structure rate, ASSD and HD95 per method and scenario |
| `confirmatory/spectral_signature.csv` | Condition number, effective rank and gate statistics per scenario |
| `confirmatory/operator_feature_decomposition.csv` | Clean or corrupted features crossed with the clean or corrupted operator |
| `confirmatory/operator_activity.csv`, `confirmatory/failure_monitor.csv` | Activity of the capped operators; label-free failure monitor |
| `confirmatory/figures/`, `confirmatory/tables/` | Figures and LaTeX table bodies |
| `exploratory/` | Notebooks and summary table of the earlier exploratory benchmark that generated the hypotheses |

## Data

Medical Segmentation Decathlon, Task 04 (Hippocampus, T1-weighted MRI; anterior and posterior structures), publicly available at <http://medicaldecathlon.com>. The dataset is not redistributed here; the notebook downloads it.

## Confirmatory protocol

- Network window 40 x 56 x 44 voxels (retains all labelled voxels); per-volume intensity scaling to [0, 1].
- Split: 182 training, 26 validation, 52 test cases (fixed permutation, archived).
- Training: AdamW (learning rate 3e-4, weight decay 1e-4), batch size 4, at most 80 epochs, early stopping on clean validation Dice.
- Corruptions, identical for every model and seed: Gaussian noise and Rician noise (0.05, 0.10, 0.15), Gaussian blur (0.5, 1.0, 1.5 voxels), k-space truncation (central fraction 0.75, 0.50, 0.35), and blur 1.0 followed by noise 0.10.
- Endpoints: Dice, missed-structure rate, ASSD and HD95.
- Statistics: paired differences over seeds and cases, crossed bootstrap (5,000 resamples), Wilcoxon signed-rank tests with Holm adjustment.

## Running

Open `Cholesky_Whitening_Confirmatory.ipynb` in Google Colab or Jupyter with a GPU and run all cells. Finished runs are stored one by one and skipped on restart. Set `SMOKE = True` (or the environment variable `SMOKE=1`) for a short end-to-end check on synthetic volumes.

## Licence

MIT — see [LICENSE](LICENSE).

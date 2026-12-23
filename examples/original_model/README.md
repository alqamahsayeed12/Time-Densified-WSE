# Original manuscript model inference

Run the original ten dense networks and convolutional ensemble on daily input
predictors, without retraining. The notebook saves predictions, checks numerical
reproduction, and plots a daily water-level time series.

## Quick start

Use Python 3.12 in a separate environment. From this directory:

```bash
python -m pip install -r requirements.txt
python -m notebook original_manuscript_inference.ipynb
```

Select **Run All**. `original_manuscript_inference_executed.ipynb` also includes
the completed sample run and its embedded line plot.

## Included sample and checkpoints

- `models/`: all eleven unchanged original `4_0_` checkpoints, plus a manifest
  recording checksums, trained feature order, saved scaler bounds and provenance.
- `data/sample_inputs.csv`: 731 real daily predictor rows for station
  `0000000000556`, 1 January 2023–31 December 2024, previously used in manuscript
  Figure 1. The station was selected before inspecting these predictions.
- `data/sample_observations.csv`: 74 Hydroweb and 10 SWOT observations, kept
  separate from the predictor rows and used only as plot overlays.
- `data/expected_predictions.csv`: reference daily predictions calculated using
  the original inference normalization function, checkpoints and station baseline.
- `data/development_parity_inputs.csv` and `data/development_saved_predictions.csv`:
  512 unique station-date records, sampled with a fixed seed from the first 12,000
  rows of the saved original development export for an additional numerical check.
- `src/wse_inference.py`: the same inference functions embedded in the notebook.
- `outputs/`: the example prediction CSV and 300 dpi time-series PNG.
- `provenance/`: selection details and numerical reproduction reports.

The notebook loads checkpoints with `compile=False`: training losses and optimizer
state are unnecessary for prediction. Weights, architecture and activations are
unchanged. None of the experimental v5/v6 models are used.

## Predict new daily rows

Change `INPUT_CSV` and `STATION_TO_PLOT` in the configuration cell. Provide the
same 17 predictor columns listed by the notebook, with their original names and
units, a string station identifier, a date, and the saved historical station
minimum in metres. The inputs must already contain daily GLDAS, RiverAtlas and
seasonal predictor values. The notebook does not fetch or prepare forcing data.

The saved bounds are applied in the trained feature order. The ensemble receives
the 17 predictors followed by D1–D9, D0, with base-output scaling maxima of 75 m.
No scaler is fitted on the new sample, and out-of-range values are not clipped.
Missing predictors, inconsistent baselines and duplicate station-date inputs
raise errors. Missing dates are not interpolated.

The output retains input columns and adds D0–D9, `estimated_relative_wse_m` and
`estimated_absolute_wse_m`. The absolute output adds the saved station baseline.
Observations are never input features.

## Preserve the original baseline references

For this example station, the original daily inference script uses **63.25 m**
from `Scalars/ID_specific_max_min.csv`. The saved development workflow uses
**62.91 m** from `Scalars/ID_specific_max_min_4_0_.csv`. This example preserves
both original references: the daily sample uses 63.25 m, while the separate
development check retains each record's development baseline. The 0.34 m
difference is documented rather than silently corrected.

For a new time period, use a compatible stored station minimum. Do not estimate
a replacement baseline from the short new input sample.

## Numerical checks and interpretation

All seven code cells completed in a fresh local kernel with the runtime versions
listed in `requirements.txt` and the manifest. The 731 daily rows reproduce the
original inference calculations exactly in that runtime. The 512-record check
matches every base output and the ensemble to within 0.000001 m; exact per-output
differences and tolerances are recorded in `provenance/` and the manifest.

These are numerical reproduction checks on included samples, not new independent
scientific validation. The example does not replace the complete six-month SWOT
validation or demonstrate transfer to unobserved basins. The original model's
previously diagnosed activation saturation and horizontal prediction bands can
remain present. See the repository README for the dataset citation and broader
limitations.

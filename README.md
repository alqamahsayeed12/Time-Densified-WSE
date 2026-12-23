
# Time-Densified-WSE

This repository contains the Python code supporting the manuscript:

**A Global Daily River Water Surface Elevation Dataset Bridging Legacy Satellite Altimetry and SWOT**

**Authors:** Chinmay Deval, Alqamah Sayeed, and Ashutosh Limaye

## Overview

This project provides a deep learning framework for reconstructing daily river water surface elevation (WSE) from historical satellite altimetry observations and environmental predictors.

The resulting dataset covers **23,794 Hydroweb virtual-station locations** worldwide from January 1, 2008, through May 31, 2025. Of these, **9,184 locations** are included in the Hydroweb–SWOT co-located subset used for observational evaluation.

The reconstruction framework combines:

- **Hydroweb:** Historical satellite-altimetry WSE observations used as training targets.
- **GLDAS:** Daily meteorological and hydrological predictors.
- **RiverAtlas:** Static river and catchment attributes.
- **Sun–Earth distance:** Seasonal predictor.
- **SWORD v16:** River-network nodes used for spatial association.
- **SWOT:** Independent observational comparisons using co-located river-node WSE measurements.

SWOT WSE observations are not used as input predictors or supervised training targets.

## Model Architecture

The framework uses a two-stage neural network ensemble:

1. **Base models:** Ten dense neural networks, each receiving 17 input predictors and producing relative WSE estimates.
2. **Stacking model:** A one-dimensional convolutional neural network combining the ten base-model predictions with the original predictors to produce the final relative WSE estimate.

The historical minimum Hydroweb WSE at each station is added back to restore the absolute elevation reference.

The networks use a custom loss function based on the Index of Agreement (IOA).

## Repository Structure

```text
Time-Densified-WSE/
├── README.md
├── LICENSE
├── src/
└── examples/
    └── original_model/       # Runnable notebook, real sample inputs, 11 checkpoints
```

## Run the original model

The [example notebook](examples/original_model/README.md) uses the ten fold models and the ensemble from the manuscript to estimate daily water surface elevation. It includes two years of data for the station in Figure 1.

Each of the ten fold models estimates water level in metres above the station minimum. The ensemble was trained on scaled versions of those estimates, with 0 m represented by 0 and 75 m by 1. The notebook uses that same scale, so a fold estimate of 15 m is passed to the ensemble as 0.20.

The ensemble returns its own estimate in metres above the station minimum. For the Figure 1 station, the minimum saved during development is **62.91 m**. If the ensemble estimates a water level 3 m above that minimum, the notebook reports an absolute water surface elevation of **65.91 m**.

```bash
cd examples/original_model
python -m pip install -r requirements.txt
python -m notebook original_manuscript_inference.ipynb
```

Select **Run All** to save the daily estimates and plot them alongside Hydroweb and SWOT observations.

## Dataset Availability

The published reconstructed WSE dataset is available on Zenodo:

**https://doi.org/10.5281/zenodo.24477396**

The dataset includes:

- Daily reconstructed WSE time series in Parquet format.
- Geospatial station information in GeoJSON format.
- Basin-specific Parquet files organized into geographic archives.
- Location-specific validation metrics against Hydroweb and SWOT observations.
- Supporting documentation and basin-level file inventory.

## Validation and Limitations

The reconstructed WSE estimates are evaluated against historical Hydroweb observations and co-located SWOT node observations.

Performance varies across river locations and hydrological regimes. The model-development and stacking procedure does not constitute strictly independent out-of-fold validation of the complete stacked ensemble.

The available comparisons do not establish model generalization to entirely unobserved basins. Users should consult the location-specific validation metrics when assessing the suitability of the reconstructed WSE records for particular applications.

## Citation

If you use the reconstructed dataset, please cite:

Deval, C., Sayeed, A., & Limaye, A. (2026). *Continuous Water Surface Elevation Estimates Using Deep Learning with Legacy Altimetry and Surface Water and Ocean Topography Data* [Dataset]. Zenodo.

https://doi.org/10.5281/zenodo.24477396

**Associated Publication:**

Deval, C., Sayeed, A., & Limaye, A. *A Global Daily River Water Surface Elevation Dataset Bridging Legacy Satellite Altimetry and SWOT*. Scientific Data. (Under review)

**DOI:** To be added upon publication.

The citation and DOI for the associated Scientific Data article will be updated once the manuscript is published.

## License

See the `LICENSE` file for the software license.

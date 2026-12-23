# Estimate daily water surface elevation

This example runs the ten fold models and the ensemble from the manuscript on 731 days of data for the Amazon station in Figure 1 (2023–2024).

## Run the notebook

From this directory, use a Python 3.12 environment:

```bash
python -m pip install -r requirements.txt
python -m notebook original_manuscript_inference.ipynb
```

Select **Run All**. The notebook writes the daily estimates and line plot to `outputs/`. Open `original_manuscript_inference_executed.ipynb` to see the completed example.

## Scaling and station minimum

Each of the ten fold models estimates water level in metres above the station minimum. The ensemble was trained on scaled versions of those estimates, with 0 m represented by 0 and 75 m by 1. The notebook uses that same scale, so a fold estimate of 15 m is passed to the ensemble as 0.20.

The ensemble returns its own estimate in metres above the station minimum. For the Figure 1 station, the minimum saved during development is **62.91 m**. If the ensemble estimates a water level 3 m above that minimum, the notebook reports an absolute water surface elevation of **65.91 m**.

## Use your own daily inputs

Set `INPUT_CSV` and `STATION_TO_PLOT` in the first code cell. Follow the column names and units in `data/sample_inputs.csv`. Supply the 17 daily predictors, station ID (as a string), date and development station minimum in metres. Use one row per station and date. The notebook checks the minimum against the station record in `models/manifest.json`.

The ensemble takes the 17 predictors followed by the fold estimates in the order D1–D9, D0. The output includes each fold estimate, the ensemble’s relative estimate and the absolute elevation. Hydroweb and SWOT measurements appear only on the plot.

## Check the results

The notebook compares all 731 days with reference calculations and checks a separate sample of 512 station-date records against saved development predictions. The largest difference in the development check was less than 0.000001 m. These checks reproduce the calculations. The manuscript reports the six-month comparison against SWOT observations.

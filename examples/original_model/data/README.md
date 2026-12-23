# Sample data

`sample_inputs.csv` contains 731 daily rows for the previously illustrated
manuscript station 0000000000556, covering 2023–2024. Predictor columns preserve
the original names and units; station IDs must be read as strings.

`sample_observations.csv` provides 74 Hydroweb and 10 SWOT observations for plot
overlays. These measurements are separate from the predictor inputs.

`expected_predictions.csv` contains the original-calculation daily reference.
The two `development_*` files provide a separate 512-row numerical comparison
against stored original development predictions. Neither comparison constitutes
new independent validation. Selection details are recorded in `../provenance/`.

# Reproduction records

`sample_provenance.json` records the input selection, source-project filenames,
source file sizes and timestamps, station baseline, and observation counts.

`original_inference_parity.json` records numerical differences against the
original daily calculations and a separate sample of saved original development
predictions. Original script fingerprints are retained in the model manifest;
full development tables and scripts are not needed to run the notebook.

`notebook_execution.json` records completion of all seven notebook code cells.
No retraining was performed. These records establish numerical reproduction on
the included samples, not independent predictive validation.

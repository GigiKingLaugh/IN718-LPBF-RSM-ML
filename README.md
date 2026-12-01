# IN718: RSM and machine learning for process-window identification

## Files

- `IN718_RSM_ML.ipynb`: analysis notebook.
- `training_setting_means_display.csv`: 13 setting means and replicate counts transcribed from the displayed table in the supplied notebook; density and the center-point standard deviation are rounded to six decimal places. **Not raw measurements.**
- `training_raw_template.csv`: header-only template for the original 17 observations. 
- `validation_reported_means.csv`: nine reported validation conditions and density means.
- `reported_table8_rounded.csv`: historical Table 8 predictions at three decimal places in density fractions; reference only, not model input.
- `requirements.txt`: package versions used for testing.

## Running the analysis

Install the dependencies in a clean Python environment (`python -m pip install -r requirements.txt`). Launch JupyterLab in this directory and run all cells in order. The notebook defaults to `DATA_MODE = "summary"`, using the rounded setting means. To reproduce the observation-level ANOVA, add `training_raw.csv` and change the mode to `raw`. Keep the original observation order, since the inner cross-validation split depends on the order of distinct settings. Results are written to separate `results_summary` or `results_raw` directories. The optional fine-grid count is disabled by default; set `RUN_FINE_GRID = True` to compute it.

## Data and units

| Column | Meaning |
|---|---|
| Power_W | Laser power (W) |
| Speed_mm_s | Scan speed (mm/s) |
| Hatch_mm | Hatch spacing (mm) |
| Relative_density / Measured_mean | Relative density, fraction from 0 to 1 |
| n | Number of observations at a setting |
| sd | Reported sample standard deviation of the density fraction |
| Reported_plusminus_untyped | Reported uncertainty field; definition not established in the supplied notebook |

RSM ANOVA uses the 17 observations, including five center observations. The six predictive models use the 13 setting means. The pure-error test assumes independent replicate observations. The full RSM is rank deficient when the center is held out; the original least-squares solution is retained and the fold is flagged. Reduced RSM learning-curve fits at six training settings can also be rank deficient. The learning curves use fixed hyperparameters and different split sizes for full RSM. The permutation analysis is descriptive.


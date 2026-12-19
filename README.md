# Predicting land surface temperature in Kolkata with Random Forest

Can a model trained in western Kolkata estimate land surface temperature in eastern Kolkata? For the Landsat 9 scene acquired on **25 April 2024**, a Random Forest achieved a mean absolute error (MAE) of **3.384 °C** on the eastern test pixels. This was **31.5% lower** than the error from assigning every test pixel the western training mean.

(figures/kolkata_three_heat_maps.png)

The observed and predicted maps share a temperature scale. In the error map, red indicates overprediction, blue indicates underprediction, and near-white indicates a prediction close to the Landsat estimate.

## Data and study design

| Component | Details |
|---|---|
| Satellite scene | Landsat 9, `LC09_L2SP_138044_20240425_20240502_02_T1` |
| Acquisition date | 25 April 2024 |
| Training area | Western Kolkata, 88.28–88.34° E and 22.53–22.59° N |
| Test area | Eastern Kolkata, 88.40–88.46° E and 22.53–22.59° N |
| Predictors | Normalized Difference Vegetation Index (NDVI) and Normalized Difference Built-up Index (NDBI) |
| Target | Landsat-derived land surface temperature (°C) |
| Baseline | Western training-area mean temperature, approximately 46.07 °C |

## Workflow

1. **Prepare the data in Google Earth Engine.** Extract NDVI, NDBI and land surface temperature from the same Landsat scene. NDVI describes vegetation greenness, while NDBI provides an indicator of built-up surfaces.
2. **Train in the west and predict in the east.** Fit a Random Forest regressor using western pixels, then apply it to the two predictor layers in the eastern study area. Holding out a separate area tests how well the learned relationship transfers across locations.
3. **Map the prediction errors.** Export three eastern GeoTIFFs: Landsat-derived temperature, predicted temperature and signed error. Calculate signed error as `predicted − observed`, in °C.
4. **Evaluate in Python.** Compare the forest and baseline on the same eastern pixels, retaining locations where both the observation and prediction are valid.

## Results

| Model | MAE on eastern test pixels |
|---|---:|
| Western training-mean baseline | 4.943 °C |
| Random Forest using NDVI and NDBI | **3.384 °C** |

MAE is the average size of a prediction error, regardless of its direction. The forest reduced that error by approximately **1.56 °C per pixel** relative to the baseline. The signed-error map shows where predictions were too warm or too cool, a distinction the overall MAE cannot show.

## Repository contents

| File | Purpose |
|---|---|
| `gee/kolkata_urban_heat.js` | Earth Engine script for preparing the scene, training the forest and exporting rasters |
| `notebooks/kolkata_urban_heat.ipynb` | Google Colab notebook for mapping and pixel-level evaluation |
| `figures/kolkata_three_heat_maps.png` | Observed temperature, prediction and signed-error maps |
| `results/kolkata_east_model_evaluation.csv` | Baseline and Random Forest evaluation results |

## Reproduce the analysis

1. Run `gee/kolkata_urban_heat.js` in the Google Earth Engine Code Editor.
2. Start the three GeoTIFF exports from the **Tasks** tab. Download the observed, predicted and error rasters for eastern Kolkata, preserving their filenames.
3. Open `notebooks/kolkata_urban_heat.ipynb` in Google Colab. Run the three-map cell and select all three GeoTIFFs together when prompted.
4. Run the evaluation cells in order. For the baseline comparison, enter the western training mean from this run: `46.07153651279422` °C.
5. Compare the resulting MAE values with `results/kolkata_east_model_evaluation.csv`.

## Scope and limitations

This project evaluates geographic transfer between two areas of Kolkata on a single acquisition date. Performance across seasons, years and other cities remains untested. The reference values are satellite-derived **surface temperatures**. Assessing near-surface air temperature or human heat exposure would require additional observations.

## Author

**Adrija Gon** · Independent geospatial machine learning project

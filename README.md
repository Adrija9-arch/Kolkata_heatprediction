# Kolkata_heatprediction
Predicting land surface temperature in Kolkata with Landsat 9 and Random Forest. Trained in Google Earth Engine on western Kolkata and evaluated in Python on eastern Kolkata, the model reduced mean absolute error by 31.5% versus a training-mean baseline on 25 April 2024.
# Predicting land surface temperature in Kolkata with Random Forest

## Research question

Can a Random Forest trained on western Kolkata predict land surface temperature
in eastern Kolkata more accurately than assigning every eastern pixel the
western training mean?

## Data and methods

I used a Landsat 9 scene acquired on 25 April 2024
(`LC09_L2SP_138044_20240425_20240502_02_T1`). The predictors were the
Normalized Difference Vegetation Index (NDVI) and Normalized Difference
Built-up Index (NDBI). The target was Landsat-derived land surface
temperature in °C.

I trained the Random Forest in Google Earth Engine using western Kolkata
pixels and held out eastern Kolkata for testing. In Python, I compared
predictions with observed temperatures wherever both rasters had valid data.
The baseline assigned the western training mean of 46.07 °C to every test pixel.

## Model evaluation

| Model | Eastern Kolkata MAE |
|---|---:|
| Western training mean | 4.943 °C |
| Random Forest | 3.384 °C |

The Random Forest reduced mean absolute error by approximately **31.5%**
relative to the baseline. On average, its predictions differed from the
Landsat-derived temperatures by **3.384 °C** across the evaluated eastern pixels.

![Observed land surface temperature, Random Forest prediction and signed prediction error in eastern Kolkata](figures/kolkata_three_heat_maps.png)

The first two panels share a temperature scale. In the error panel,
red indicates overprediction and blue indicates underprediction.
Signed error is predicted temperature minus observed temperature.

## Reproduce the analysis

1. Run `gee/kolkata_urban_heat.js` in the Earth Engine Code Editor.
2. Start the three export tasks and download the observed, predicted and
   error GeoTIFFs for eastern Kolkata.
3. Open `notebooks/kolkata_urban_heat.ipynb` in Google Colab and run the
   mapping and evaluation cells in order. Select all three GeoTIFFs when prompted.
4. For the baseline comparison, enter the western training mean from this
   run: 46.07153651279422 °C.
5. Compare the resulting scores with `results/kolkata_east_model_evaluation.csv`.

## Interpretation and scope

The result measures spatial transfer between two areas of Kolkata on one
satellite acquisition date. Performance on other dates, in other seasons,
or in other cities remains untested.

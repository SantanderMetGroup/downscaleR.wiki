**downscaleR: An R package for Bias Correction and Statistical Downscaling**

**downscaleR** is an R package for empirical-statistical downscaling focusing on daily data and covering the most popular approaches and techniques (quantile mapping, analogs, regression, generalized regression, neural networks). This package has been conceived to work in the framework of both seasonal forecasting and climate change studies and is part of the [climate4R framework](http://www.meteo.unican.es/climate4r), formed by `loadeR`, `transformeR`, `downscaleR` and `visualizeR`.

This wiki provides an up-to-date description of the package functionalities, with some worked examples:

0. [Package Installation](https://github.com/SantanderMetGroup/downscaleR/wiki/installation)
1. [Data manipulation with `transformeR`](https://github.com/SantanderMetGroup/downscaleR/wiki/data-manipulation)
2. [Bias Correction](https://github.com/SantanderMetGroup/downscaleR/wiki/bias-correction-and-model-output-statistics-(MOS))
    1. [Calibration and cross validation](https://github.com/SantanderMetGroup/downscaleR/wiki/calibration-and-cross-validation)
        1. [Working with a moving window](https://github.com/SantanderMetGroup/downscaleR/wiki/working-with-a-moving-window-(introducing-seasonality))
    2. [Bias correction of climate change projections](https://github.com/SantanderMetGroup/downscaleR/wiki/bias-correction-of-climate-change-projections)
    3. [Bias correction of seasonal forecasts](https://github.com/SantanderMetGroup/downscaleR/wiki/bias-correction-of-seasonal-forecasts)
    4. [How to contribute with new bias correction methods](https://github.com/SantanderMetGroup/downscaleR/wiki/how-to-contribute-with-new-bias-correction-methods)
3. [Downscaling: Perfect Prognosis Approach](https://github.com/SantanderMetGroup/downscaleR/wiki/perfect-prognosis)
    1. [Preparing predictor data](https://github.com/SantanderMetGroup/downscaleR/wiki/preparing-predictor-data) 
    2. [Training and cross-validation](https://github.com/SantanderMetGroup/downscaleR/wiki/training-and-cross-validation) 
    3. Downscaling climate change projections
    4. [Downscaling seasonal forecasts](http://meteo.unican.es/work/downscaler/wiki/html/PPapplycationSeasonalForecast.html) 
<!---
    1. [Simple application of the analog method](https://github.com/SantanderMetGroup/downscaleR/wiki/analogs) 
    2. Simple application of linear regression
    3. [Simple application of (Generalized) Linear Regression](https://github.com/SantanderMetGroup/downscaleR/wiki/glm) 
    4. Conditioning to Weather Types
2. [Downscaling climate change projections](https://github.com/SantanderMetGroup/downscaleR/wiki/downscaling-projections) 
-->   

***

The development of this package has been partially supported by the [SPECS](http://specs-fp7.eu) project (Grant Agreement 308378) and was used in the [SPECS hands-on training school on seasonal forecasting and downscaling](http://www.meteo.unican.es/projects/specs/workshop2014) held in Santander (Spain), from 10-12 September 2014 (see the wiki for an up-to-date version of the code used in the course).

<!---
* [Validation of seasonal forecasts](https://github.com/SantanderMetGroup/downscaleR/wiki/Validation) (DOLO?)
* Basic prostprocess: dealing with bias/drift (Jose)
* Statistical downscaling methods
 * ["bias-correction" and Model Output Statistics (MOS)](https://github.com/SantanderMetGroup/downscaleR/wiki/Bias-Correction-and-Model-Output-Statistics-%28MOS%29) (Sixto y Juaco) 
 * Perfect prognosis approaches (Juaco)
* Examples 
 * [A simple example of downscaling](https://github.com/SantanderMetGroup/downscaleR/wiki/Minimal-dowsncaling-example)
 * [Practices for ECOMS hands-on training](https://github.com/SantanderMetGroup/downscaleR/wiki/Hands-on-Training) (JUACO)
-->
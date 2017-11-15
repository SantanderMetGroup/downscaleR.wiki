**downscaleR: An R package for Statistical Downscaling**

_Bedia, J., Iturbide, M., Herrera, S., Manzanas, R., Baño, J. and Gutiérrez, J.M._

**downscaleR** is an R package for empirical-statistical downscaling focusing on daily data and covering the most popular approaches (bias correction, Model Output Statistics, Perfect Prognosis) and techniques. This package has been conceived to work in the framework of both seasonal forecasting and climate change studies. Thus, it considers ensemble members as a basic dimension of the data structure. 

This package is part of the **climate4R bundle**, formed by [loadeR](https://github.com/SantanderMetGroup/loadeR), [transformeR](https://github.com/SantanderMetGroup/transformeR), downscaleR and [visualizeR](https://github.com/SantanderMetGroup/visualizeR).

This wiki provides an up-to-date description of the package functionalities, with some worked examples:

0. [Package Installation](https://github.com/SantanderMetGroup/downscaleR/wiki/Installation)
1. [Standard data manipulation](https://github.com/SantanderMetGroup/downscaleR/wiki/Standard-data-manipulation)
2. [Bias Correction](https://github.com/SantanderMetGroup/downscaleR/wiki/Bias-Correction-and-Model-Output-Statistics-(MOS))
    1. [Simple application of the methods](https://github.com/SantanderMetGroup/downscaleR/wiki/Simple-application-of-the-methods)
        1. [Working with a moving window (introducing seasonality)](https://github.com/SantanderMetGroup/downscaleR/wiki/Working-with-a-moving-window-(introducing-seasonality))
    2. [Application to Seasonal Forecasts](https://github.com/SantanderMetGroup/downscaleR/wiki/Application-to-Seasonal-Forecasts)
    3. [How to contribute with new bias correction methods](https://github.com/SantanderMetGroup/downscaleR/wiki/How-to-contribute-with-new-bias-correction-methods)
3. [Perfect Prognosis Approach](https://github.com/SantanderMetGroup/downscaleR/wiki/perfect_prog)
    1. [Simple application of the analog method](http://meteo.unican.es/work/downscaler/wiki/html/PPsimpleApplicationAnalogs.html) 
    2. Simple application of linear regression
    3. [Simple application of Generalized Linear Regression (GLM)](http://meteo.unican.es/work/downscaler/wiki/html/PPsimpleApplicationGlm.html) 
    4. Conditioning to Weather Types
    5. [Application to Seasonal Forecasts](http://meteo.unican.es/work/downscaler/wiki/html/PPapplycationSeasonalForecast.html) 
   

***

The development of this package has been supported by the [SPECS](http://specs-fp7.eu) project (Grant Agreement 308378) and was used in the [SPECS hands-on training school on seasonal forecasting and downscaling](https://github.com/SantanderMetGroup/downscaleR/wiki/Workshop_practice_schedule) held in Santander (Spain), from 10-12 September 2014.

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
# downscaleR: An R package for Statistical Downscaling

**downscaleR** is an R package for climate data access and analysis, with a special focus on empirical-statistical downscaling of daily data.  Although this package has been essentially conceived for seasonal forecasting, most of its functionality can be also applied in the framework of climate change studies. 

A special emphasis has been done on easing data access, responding to the particular needs of the statistical downscaling community, but also to other climate data users from different disciplines, in a most efficient way. On the one hand, data access can be performed either locally or remotely in a user-transparent way, shifting from the classical file-oriented philosophy to the dataset-driven data access, enormously simplifying the data gathering process while providing the maximum flexibility regarding file structure and formats. On the other hand, a special focus has been done on data homogenization. 

The functionalities of **downscaleR** are enhanced by the [ecomsUDG.Raccess](https://github.com/SantanderMetGroup/ecomsUDG.Raccess) package which allows to remotely access data from several state-of-the-art climate observations, reanalysis and seasonal forecasting databases stored at the [ECOMS User Data Gateway](http://meteo.unican.es/ecoms-udg) (take a look at the current [ECOMS-UDG catalog](http://meteo.unican.es/trac/wiki/udg/ecoms/dataserver/listofvariables)).

This wiki provides an up-to-date description of the package functionalities, with some worked examples:

0. [Package Installation](https://github.com/SantanderMetGroup/downscaleR/wiki/installation)
1. Model Data (reanalysis and seasonal forecasts)
 1. [Dataset definition](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/MDdatasetDefinition.html)
 2. [Accessing and loading (local and remote) data with package loadeR](https://github.com/SantanderMetGroup/loadeR/wiki)
 3. [Access to remote datasets from ECOMS-UDG](https://meteo.unican.es/trac/wiki/udg/ecoms/RPackage) (requires [ecomsUDG.Raccess](https://github.com/SantanderMetGroup/ecomsUDG.Raccess) package).
2. Observations (station and gridded data)
 1. [Standard (ASCII) format for station data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/OformatStationData.html)
 2. [Accessing and loading station data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/OaccessingLoadingStationData.html)
 3. [Accessing and loading grid data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/OaccessingGridData.html)
3. [Standard data transformation](https://github.com/SantanderMetGroup/downscaleR/wiki/dataTransformation)
 1. [Time aggregation](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/SDTtimeAggregation.html)
 2. [Subsetting](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/SDTsubsetting.html)
 3. [Regridding and interpolation](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/SDTregridding.html)
 4. [Principal Components (and EOFs)](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/SDTprinCompEOF.html)
 5. Clustering and Weather Types
4. Visualizing and validating seasonal forecasts

 <!--1. [Visualization](https://github.com/SantanderMetGroup/downscaleR/wiki/Visualization)-->
 <!--2. [Verification](https://github.com/SantanderMetGroup/downscaleR/wiki/Verification)-->
 <!--[DEMO: Tercile - Plot](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/R_practice_BC.html)-->

5. Statistical Downscaling Methods (SDMs)
 1. [Bias Correction](https://github.com/SantanderMetGroup/downscaleR/wiki/Bias-Correction-and-Model-Output-Statistics-(MOS))
    1. [Simple application of the methods](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/BCSimpleApplication_station.html)
        1. [Working with a moving window (introducing seasonality)](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/BSexampleOfMovingWindow.html)
    2. [Application to Seasonal Forecasts](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/BCseasonalForecast.html)
 2. [Perfect Prognosis Approach](https://github.com/SantanderMetGroup/downscaleR/wiki/perfect_prog)
    1. [Simple application of the analog method](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/PPsimpleApplicationAnalogs.html) 
    2. Simple application of linear regression
    3. [Simple application of Generalized Linear Regression (GLM)](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/PPsimpleApplicationGlm.html) 
    4. Conditioning to Weather Types
    5. [Application to Seasonal Forecasts](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/PPapplycationSeasonalForecast.html) 
   

***
![](http://www.meteo.unican.es/files/logos/logo_specs.png) The development of this package has been supported by the [SPECS](http://specs-fp7.eu) project (Grant Agreement 308378) and was used in the [SPECS hands-on training school on seasonal forecasting and downscaling](https://github.com/SantanderMetGroup/downscaleR/wiki/Workshop_practice_schedule) held in Santander (Spain), from 10-12 September 2014.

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
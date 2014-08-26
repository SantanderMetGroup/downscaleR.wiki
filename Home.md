![](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/home/TracLogoGrupo.png)


# What is downscaleR?

`downscaleR` is a R package for empirical-statistical downscaling mainly focused on daily series, together with a framework for data access based on the User Data Gateway (UDG) concept (see e.g. the [ECOMS-UDG](http://meteo.unican.es/ecoms-udg) for state-of-the-art seasonal forecasts). This package has been conceived for seasonal forecasting, most of its functionality can be also applied in the framework of climate change with minor modifications.

* Observation Data
 * [Stations Data Format](https://github.com/SantanderMetGroup/downscaleR/wiki/Observation-Data-format)
 * [Accessing and loading station data](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data)
* Model Data (reanalysis and seasonal forecasts)
 * [Accessing and loading model data](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets)
 * [Extension for seasonal forecast (dealing with lead month and members)](http://meteo.unican.es/ecoms-udg/RPackage)
* [Validation of seasonal forecasts](https://github.com/SantanderMetGroup/downscaleR/wiki/Validation) (DOLO?)
* Basic prostprocess: dealing with bias/drift (Jose)
* Statistical downscaling methods
 * ["bias-correction" and Model Output Statistics (MOS)](https://github.com/SantanderMetGroup/downscaleR/wiki/Bias-Correction-and-Model-Output-Statistics-%28MOS%29) (Sixto y Juaco) 
 * Perfect prognosis approaches (Juaco)
* Examples 
 * [A simple example of downscaling](https://github.com/SantanderMetGroup/downscaleR/wiki/Minimal-dowsncaling-example)
 * [Practices for ECOMS hands-on training](https://github.com/SantanderMetGroup/downscaleR/wiki/Hands-on-Training) (JUACO)
This section describes two approaches used to post-processing the direct output of the numerical modeling: Bias corection techniques and Model Output Statistics. As a difference with the Perfect Prog approach, these two methodologies use the same variable from the GCM (or RCM) and the local observations (e.g. 2-meters air temperature or precipitation amount).

## Bias Correction:

In the [downscaleR R-package](https://github.com/SantanderMetGroup/downscaleR/), the user can find the main bias correction techniques used in the literature (delta method, qq-mapping, etc...) and other recently published (ISI-MIP). For a more detailed description, the user is referred to the main publications describing these techniques which are included at the end of this page.

All the bias correction methods implemented in downscaleR are included in the functions [biasCorrection](https://github.com/SantanderMetGroup/downscaleR/wiki/blob/master/R/dataInventory.R|biasCorrection) and [isimip](https://github.com/SantanderMetGroup/downscaleR/wiki/blob/master/R/dataInventory.R|isimip). These two functions work directly with the object obtained loading [Observations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data) and/or [Simulations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets) with the downscaleR or the [ECOMS-UDG R-access](https://github.com/SantanderMetGroup/ecomsUDG.Raccess) packages.

The methods available are qqmap, delta, unbiasing, scaling, Piani (precipitation) and ISI-MIP. Dealing with precipitation, a frequency adaptation is implemented to alleviate the problem that arise when the dry day frequency in the raw model output is larger than in the observations, which would lead to a strong positive bias after the correction when using q-q map ([Wilcke et al. 2013](http://link.springer.com/article/10.1007%2Fs10584-013-0845-x)). More often the model overestimates the light precipitation frequency (drizzling-effect), which is caught by the q-q map automatically.

* **Delta**
This is the simplest bias correction method, which consist on adding to the observations the mean change signal (delta method). According to  [Amengual et al. 2012](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-10-05024.1) this would be the case g=1 and f=0. This method is applicable to any kind of variable but it is preferable to not apply it to bounded variables (e.g. precipitation, wind speed, etc.) because could be obtained values out of range.

```rout
# We estimate the unbiased simulation: Delta Method
> sim <- biasCorrection (obs, pred, sim, method = "delta")
```

* **Unbiasing**
This method is very similar to the delta method but, in this case, the correction consist on adding to the simulation the mean diference between the observations and the simulation in the train period. This method is preferably applicable to unbounded variables (e.g. temperature).

```rout
# We estimate the unbiased simulation: Unbiasing
> sim <- biasCorrection (obs, pred, sim, method = "unbiasing")
```
* **Scaling**
This method consists on scaling the simulation by the quotient of the mean observed and simulated in the train period. This method is preferably applicable to variables with a lower bound, such as precipitation, because it preserves the frequency also. 

```rout
# We estimate the unbiased simulation: Scaling
> sim <- biasCorrection (obs, pred, sim, method = "scaling", pr.threshold = 1)
```
* **qqmap**
This is a very extended bias correction method which consists on calibrating the simulated Cumulative Distribution Function (CDF) by adding to the observed quantiles both the mean delta change and the individual delta changes in the corresponding quantiles. This is equivalent to f=g=1 in [Amengual et al. 2012](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-10-05024.1). This method is applicable to any kind of variable.

```rout
# We estimate the unbiased simulation: QQ-Map
# Temperature or other variable
> sim <- biasCorrection (obs, pred, pred, method = "qqmap") 
# In the case of precipitation we should include the threshold considered of wet/dry days
> sim <- biasCorrection (obs, pred, pred, method = "qqmap", pr.threshold = 1)
```

* **Piani**
This method is based on the initial assumption that both observed and simulated intensity distributions are well approximated by the gamma distribution, therefore is a parametric q-q map that uses the theorical instead of the empirical distribution. It is described in  [Piani et al. 2010](http://link.springer.com/article/10.1007%2Fs00704-009-0134-9). It is only applicable to precipitation.

```rout
# We estimate the unbiased simulation: Piani et al. 2010
> sim <- biasCorrection (obs, prd, sim, method = "piani", pr.threshold = 1)
```

* **ISI-MIP**
Recently,  [Hempel et al.2013](http://www.earth-syst-dynam.net/4/219/2013/esd-4-219-2013.pdf) proposed a new bias correction methodology within the ISI-MIP Project, the first Inter-Sectoral Impact Model Intercomparison Project, funded by the German Federal Ministry of Education and Research (BMBF). This method has been developed to preserve the change signal (trend, climate change signal, etc.) and can be applied to several variables (precipitation, mean, maximum and minimum temperature, windspeed and eastward/northward components, radiation, pressure and humidity). The main difference with the rest of bias correction methods shown previously is that the ISI-MIP method includes dependencies between some variables. That is, to correct some of the variables (maximum/minimum temperatures and eastward/northward wind components) others are needed (mean temperature and windspeed). Then, this method can not be included in the biasCorrection function and we should use the isimip function.

```rout
# We estimate the unbiased simulation: ISI-MIP
# Temperature or other variable:
> sim <- isimip(obs, prd, sim)
# In the case of precipitation we should include the threshold considered of wet/dry days:
> sim <- isimip(obs, prd, sim, pr.threshold = 1)
```

## References
1. R.A.I. Wilcke, T. Mendlik and A. Gobiet (2013) Multi-variable error correction of regional climate models. Climatic Change, 120, 871–887, doi:10.1007/s10584-013-0845-x
2. A. Amengual, V. Homar, R. Romero, S. Alonso, and C. Ramis (2012) A Statistical Adjustment of Regional Climate Model Outputs to Local Scales: Application to Platja de Palma, Spain. J. Climate, 25, 939–957. doi: http://dx.doi.org/10.1175/JCLI-D-10-05024.1 
3. C. Piani, J. O. Haerter and E. Coppola (2009) Statistical bias correction for daily precipitation in regional climate models over Europe, Theoretical and Applied Climatology, 99 (1-2), 187-192, doi: 10.1007/s00704-009-0134-9
4. S. Hempel, K. Frieler, L. Warszawski, J. Schewe, and F. Piontek (2013) A trend-preserving bias correction – the ISI-MIP approach. Earth Syst. Dynam., 4, 219–236, doi:10.5194/esd-4-219-2013

## Demonstration

**Aim of the demo**

The aim of this example is to obtain a bias corrected time series of the NCEP/NCAR Reanalisys 1 in a particular location for the period 2001-2010 building upon the observed and simulated time series for the period 1991-2000, using the different bias correction techniques included in downscaleR.

All the required data for the first part of the practice are included in the built-in datasets in the downscaleR library, although note that NCEP/NCAR Reanalisys 1 data can be also accessed via the ECOMS User Data Gateway using the loadECOMS interface of the [ecomsUDG.Raccess](https://github.com/SantanderMetGroup/ecomsUDG.Raccess) package.

The example will be done on the Navacerrada weather station, close to Madrid - Spain, and for the NCEP/NCAR Reanalysis 1. but this demo could be applied for several locations or gridded datasets, and for several members of a seasonal forecasting model.

**Key inputs**

* Target variable: Mean surface daily temperature (tmean)
* Observations: GSN station data in Navacerrada (Madrid - Spain)
* Globel Circulation Model: Nearest point to Navacerrada of the NCEP/NCAR Reanalysis 1.
* Target season: Boreal winter (DJF)
* Calibration (training) period: 1991-2000
* Test period: 2001-2010
* Bias Correction methods: All the methods applicable for mean temperature (unbiasing, qq-map, ISI-MIP, etc.)

**Demo**

First of all, we must to install or load the downscaleR R-package:

```rout
# If we have not installed the "devtools" library we should do it:
>install.packages("devtools")
>library(devtools)
# Installing the downscaleR R-package
>devtools::install_github(c("SantanderMetGroup/downscaleR.java@stable","SantanderMetGroup/downscaleR@stable"))
>library(downscaleR)
```
In this example we will use the observations and simulations [included by default](https://github.com/SantanderMetGroup/downscaleR/tree/stable/inst/datasets) in the downscaleR R-package: the [GCOS Surface Network - GSN](http://gosic.org/content/gcos-surface-network-gsn-program-overview) over the Iberian Peninsula and a subset created for this R-package of the [NCEP/NCAR Reanalysis 1](http://www.esrl.noaa.gov/psd/data/gridded/data.ncep.reanalysis.html).

```rout
# Where is the dataset GSN located?
>gsn.data.dir <- file.path(find.package("downscaleR"), "datasets/observations/GSN_Iberia")
# What variables includes this dataset?
# stationInfo provides a quick overview of the dataset:
>stationInfo(gsn.data.dir)
```
![Fig1:gsnStations](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/GSN_map.png)

We use only one station of the dataset. We could choose it by name, location or identifier, but we should use the station Id as input in the loadStationData function. In our case we have chosen the Navacerrada station (_stationID = "SP000008215"_) located near Madrid.

```rout
>obs <- loadStationData(dataset = gsn.data.dir, file.format = "ascii", var="tmean", stationID = "SP000008215", season=c(12,1,2), years = 1991:2000)
```
To apply the bias correction methods we should have the same variable in the observational and the model datasets. Then, if we want to calibrate the mean temperature (_tmean_) we look for the corresponding variable in the model, 2T in our case. The downscaleR vocabulary and the inventory of the NCEP/NCAR reanalysis could help us to identify the proper variable.

```rout
>data(vocabulary)
>print(vocabulary) 
>ncep.data.dir <- file.path(find.package("downscaleR"), "datasets/reanalysis/Iberia_NCEP/Iberia_NCEP.ncml")
>ncep.inv <- dataInventory(ncep.data.dir)
>str(ncep.inv)
# We look for the nearest point of the model to the station chosen:
>col <- which((ncep.inv$T$Dimensions$lon$Values-obs$xyCoords[1])^2 == min((ncep.inv$T$Dimensions$lon$Values-obs$xyCoords[1])^2, na.rm = TRUE)) 
>row <- which((ncep.inv$T$Dimensions$lat$Values-obs$xyCoords[2])^2 == min((ncep.inv$T$Dimensions$lat$Values-obs$xyCoords[2])^2, na.rm = TRUE)) 
# We load the data in the control period to adjust the method:
>prd <- loadGridData(dataset = ncep.data.dir, var = "tas", lonLim = c(ncep.inv$T$Dimensions$lon$Values[col]-2.5,ncep.inv$T$Dimensions$lon$Values[col]+2.5), latLim= c(ncep.inv$T$Dimensions$lat$Values[row]-2.5,ncep.inv$T$Dimensions$lat$Values[row]+2.5), season=c(12,1,2), years = 1991:2000)
# We should interpolate the observations to the grid of model: we use the method "nearest" and the getGrid function to ensure spatial consistency:
>obs <- interpGridData(obs, new.grid = getGrid(prd), method = "nearest")
```
Once both the observations and model data are loaded and defined in the same locations, we can apply the bias correction methodologies available in downscaleR. To analyze properly the effect of the different methods we apply them to adjust the same _prd_ object used as control simulation.

```rout
>prd1 <- biasCorrection (obs, prd, prd, method = "unbiasing")# bias
>prd2 <- biasCorrection (obs, prd, prd, method = "qqmap")# qq-mapping
>prd3 <- isimip(obs, prd, prd)# isimip
```
We could compare the observation (black line) with the uncorrected (red line) and adjusted (blue line) series using several graphics.

```rout
>row1 <- 2
>col1 <- 2
# Time Series
>par(mfrow = c(1,3))
>plot(obs$Data[,row1,col1], type = "l", col = "black")
>lines(prd$Data[,row1,col1],  col = "red")
>lines(prd1$Data[,row1,col1],  col = "blue")
>plot(obs$Data[,row1,col1], type = "l", col = "black")
>lines(prd$Data[,row1,col1],  col = "red")
>lines(prd2$Data[,row1,col1],  col = "blue")
>plot(obs$Data[,row1,col1], type = "l", col = "black")
>lines(prd$Data[,row1,col1],  col = "red")
>lines(prd3$Data[,row1,col1],  col = "blue")
```

![Fig2:timeSeriesTrain](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/train_time_series.png)

Using the quantile-quantile plots we could see clearer the effect of the different bias correction techniques.
```rout
# Note that the observations could have missing data
>indNaN <-which(!is.na(obs$Data[,row1,col1]))
#  scatter-plots
>par(mfrow = c(1,3))
>qqplot(sort(obs$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), sort(prd$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), plot.it = TRUE, xlab = "Observations", ylab = "Prediction", col = "red")
>points(sort(obs$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), sort(prd1$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), type = "p", col = "blue", asp = 1)
>qqplot(sort(obs$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), sort(prd$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), plot.it = TRUE, xlab = "Observations", ylab = "Prediction", col = "red")
>points(sort(obs$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), sort(prd2$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), type = "p", col = "blue", asp = 1)
>qqplot(sort(obs$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), sort(prd$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), plot.it = TRUE, xlab = "Observations", ylab = "Prediction", col = "red")
>points(sort(obs$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), sort(prd3$Data[indNaN,row1,col1], decreasing = FALSE, na.last = NA), type = "p", col = "blue", asp = 1)
```
![Fig3:qqPlotTrain](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/train_qq.png)

Finally, once we know how the bias correction method work, we could apply them to unknown conditions,
```rout
# We apply in unknown conditions:
>sim <- loadGridData(dataset = ncep.data.dir, var = "tas", lonLim = c(ncep.inv$T$Dimensions$lon$Values[col]-2.5,ncep.inv$T$Dimensions$lon$Values[col]+2.5), latLim= c(ncep.inv$T$Dimensions$lat$Values[row]-2.5,ncep.inv$T$Dimensions$lat$Values[row]+2.5), season=c(12,1,2), years = 2001:2010)
>sim1 <- biasCorrection (obs, prd, sim, method = "unbiasing")# bias
>sim2 <- biasCorrection (obs, prd, sim, method = "qqmap")# qq-mapping
>sim3 <- isimip(obs, prd, sim)# isimip
# We show the resulting as time Series
>par(mfrow = c(1,3))
>plot(sim$Data[,row1,col1], type = "l", col = "black")
>points(sim1$Data[,row1,col1],  col = "blue")
>plot(sim$Data[,row1,col1], type = "l", col = "black")
>points(sim2$Data[,row1,col1],  col = "blue")
>plot(sim$Data[,row1,col1], type = "l", col = "black")
>points(sim3$Data[,row1,col1],  col = "blue")
```

![Fig4:timeSeriesTest](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/sim_time_series.png)

```rout
# or scatter-plots
>par(mfrow = c(1,3))
>plot(sort(sim$Data[,row1,col1], decreasing = FALSE, na.last = NA), col = "red", type = "p")
>points(sort(sim1$Data[,row1,col1], decreasing = FALSE, na.last = NA), col = "blue")
>plot(sort(sim$Data[,row1,col1], decreasing = FALSE, na.last = NA), col = "red", type = "p")
>points(sort(sim2$Data[,row1,col1], decreasing = FALSE, na.last = NA), col = "blue")
>plot(sort(sim$Data[,row1,col1], decreasing = FALSE, na.last = NA), col = "red", type = "p")
>points(sort(sim3$Data[,row1,col1], decreasing = FALSE, na.last = NA), col = "blue")
```
![Fig5:qqPlotTest](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/sim_qq.png)

## Thursday 11: Applying Standard Bias Correction Techniques to Seasonal Forecast.

**Learning goals:**

The goal of this practice is to apply and analyze the bias correction techniques shown in the previous demonstration to calibrate the direct output of the seasonal forecasting. To this aim, the user should follow the next steps:
* Loading data of various types from local and remote locations using the downscaleR and ecomsUDG.Raccess tools to this aim.
* Homogenize the data obtained in the previous step. 
* Apply the bias correction techniques and analyze their effect on the direct output of the model in terms of the differences between both, raw and calibrated, forecast and/or the spread of the predictions.
* Visualization of the bias corrected forecast skill and basic assessment of the quality of the predictions

**Aim of the practice:** 

The objective of this practice is to work with and to analyze the different bias correction techniques included in the loadECOMS and downscaleR packages. To this aim, we will use the functions, observations and forecast used in previous demonstration and practices.

Note that in this case we will use the datasets included in the ECOMS-UDG data server and then we must to load/install the library **ecomsUDG.Raccess** and to be logged using the username and password of the [​Thredds Administration Panel (TAP)](http://meteo.unican.es/tap/login):

```rout
>devtools::install_github(c("SantanderMetGroup/downscaleR.java@stable","SantanderMetGroup/downscaleR@stable","SantanderMetGroup/ecomsUDG.Raccess@stable"))
>library(downscaleR)
>library(ecomsUDG.Raccess)
>loginECOMS_UDG("username", "password")
```

**Data needed and methods:**

* Target variable: Mean surface daily temperature (tmean)
* Observations: [WATCH-Forcing-Data-ERA-Interim (WFDEI)](http://www.eu-watch.org/data_availability)
* Globel Circulation Model: [The NCEP Climate Forecast System Version 2 (CFSv2)](http://cfs.ncep.noaa.gov/).
* Target season: Boreal winter (DJF)
* Lead Month: 3 months, which corresponds with the initialization of September.
* Calibration (training) period: 1991-2000
* Test period: 2001-2010
* Bias Correction methods: All the methods applicable for mean temperature (unbiasing, qq-map, ISI-MIP, etc.)

**Practice Steps:**

**1** Loading the observational dataset and use some graphics to make a first preliminary analisys of the observations. In this case we will use as observations the WFDEI, which is a predefined dataset of the  [ECOMS User Data Gateway (UDG) Data Server](https://meteo.unican.es/trac/wiki/EcomsUdg/DataServer/Datasets). Load the grid points within the domain of analysis for the calibration period and the target season using the appropriate arguments of the loadECOMS function.

```rout
# For some graphics it could be useful the library fields
library(fields) # e.g: using the fields library
# Loading the observations
> obs <- loadECOMS(dataset = "WFDEI", var = "tas", lonLim = c(-15,35), latLim = c(32, 75), season = c(12,1,2), years = 1991:2000)
# Maps: Mean and standard deviation of the observations
>par(mfrow = c(1,2))
>plotMeanField(obs, multi.member = FALSE)
>obsStd <- t(apply(obs$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(obs$xyCoords$x,obs$xyCoords$y,obsStd, asp = 1, main = "Standard Deviation")
>world(add = TRUE)
```
![Fig6:observations](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/obs_properties.png)

**2** Load the seasonal forecast from the ECOMS User Data Gateway, considering again the domain of analysis, the target season and the calibration period. Explore the returned objects and estimate the bias of the forecast in the control period.

```rout
# Loading the seasonal forecast
prd <- loadECOMS(dataset = "CFSv2_seasonal_16", var = "tas", members = 1, lonLim = c(-15,35), latLim = c(32, 75), season = c(12,1,2), years = 1991:2000, leadMonth = 3, time = "DD")
# REMEMBER: We should interpolate the observations to the grid of model: we use the method "nearest" and the getGrid function to ensure spatial consistency:
obs <- interpGridData(obs, new.grid = getGrid(prd), method = "nearest")
par(mfrow = c(1,3))
plotMeanField(obs, multi.member = FALSE)
plotMeanField(prd, multi.member = FALSE)
obsMean <- t(apply(obs$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
prdMean <- t(apply(prd$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
image.plot(obs$xyCoords$x,obs$xyCoords$y,prdMean-obsMean, asp = 1, main = "Bias")
world(add = TRUE)
```
![Fig7:prdBias](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/control_period_bias.png)

**3** Load the seasonal forecast from the ECOMS User Data Gateway, considering again the domain of analysis, the target season and an unobserved/test period. Is there any difference between the control and the test periods?

```rout
# Loading an unobserved periods of the simulation:
>sim <- loadECOMS(dataset = "CFSv2_seasonal_16", var = "tas", members = 1, lonLim = c(-15,35), latLim = c(32, 75), season = c(12,1,2), years = 2001:2010, leadMonth = 3, time = "DD")
>simMean <- t(apply(sim$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>prdMean <- t(apply(prd$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>simStd <- t(apply(sim$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>prdStd <- t(apply(prd$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>par(mfrow = c(2,3))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,prdMean, asp = 1, main = "Climatology")
>world(add = TRUE)
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simMean, asp = 1, main = "Climatology")
>world(add = TRUE)
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simMean-prdMean, asp = 1, main = "Delta")
>world(add = TRUE)
>image.plot(prd$xyCoords$x,prd$xyCoords$y,prdStd, asp = 1, main = "Climatology")
>world(add = TRUE)
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simStd, asp = 1, main = "Climatology")
>world(add = TRUE)
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simStd-prdStd, asp = 1, main = "Delta")
>world(add = TRUE)
```
![Fig8:obsVSprd](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/control_period_comparison.png)

**4** Apply the bias correction techniques and compare the different results.

```rout
# In the case of the temperature these are the methods available:
>sim1 <- biasCorrection (obs, prd, sim, method = "unbiasing")# bias
>sim2 <- biasCorrection (obs, prd, sim, method = "qqmap")# qq-mapping
>sim3 <- isimip(obs, prd, sim)# isimip
>par(mfrow = c(2,2))
>plotMeanField(sim, multi.member = FALSE)
>simMean <- t(apply(sim1$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simMean, asp = 1, main = "Unbiasing")
>world(add = TRUE)
>simMean <- t(apply(sim2$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simMean, asp = 1, main = "QQ-Mapping")
>world(add = TRUE)
>simMean <- t(apply(sim3$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simMean, asp = 1, main = "ISI-MIP")
>world(add = TRUE)
```
![Fig9:bcClim](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/BC_comparison_climatologies.png)

We compare the results in terms of the mean and variability differences

```rout
>simMean <- t(apply(sim$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>simStd <- t(apply(sim$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>par(mfrow = c(2,4))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simMean, asp = 1, main = "Climatology")
>world(add = TRUE)
>sim1Mean <- t(apply(sim1$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,sim1Mean-simMean, asp = 1, main = "Unbiasing")
>world(add = TRUE)
>sim1Mean <- t(apply(sim2$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,sim1Mean-simMean, asp = 1, main = "QQ-Mapping")
>world(add = TRUE)
>sim1Mean <- t(apply(sim3$Data, FUN = mean, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,sim1Mean-simMean, asp = 1, main = "ISI-MIP")
>world(add = TRUE)
>image.plot(prd$xyCoords$x,prd$xyCoords$y,simStd, asp = 1, main = "Standard Deviation")
>world(add = TRUE)
>sim1Std <- t(apply(sim1$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,sim1Std/simStd, asp = 1, main = "Unbiasing")
>world(add = TRUE)
>sim1Std <- t(apply(sim2$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,sim1Std/simStd, asp = 1, main = "QQ-Mapping")
>world(add = TRUE)
>sim1Std <- t(apply(sim3$Data, FUN = sd, MARGIN = c(2,3), na.rm = TRUE))
>image.plot(prd$xyCoords$x,prd$xyCoords$y,sim1Std/simStd, asp = 1, main = "ISI-MIP")
>world(add = TRUE)
```

![Fig10:bcComp](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/BC_comparison_sim.png)

In order to show the spread of the spatial mean of the ensemble of bias correction methodologies we could draw the plume of the corrected seasonal forecast with the function polygon, including the multi-method mean (black line) and the direct output (red line).

```rout
>spatialMeanSim <- apply(sim$Data, MARGIN = 1, FUN = mean, na.rm = TRUE)
>spatialMean <- matrix(data = NA, ncol = 3, nrow = length(spatialMeanSim))
>spatialMean[,1] <- apply(sim1$Data, MARGIN = 1, FUN = mean, na.rm = TRUE)
>spatialMean[,2] <- apply(sim2$Data, MARGIN = 1, FUN = mean, na.rm = TRUE)
>spatialMean[,3] <- apply(sim3$Data, MARGIN = 1, FUN = mean, na.rm = TRUE)
>ens.mean <- rowMeans(spatialMean)
>dates <- as.POSIXlt(sim$Dates$start, tz="GMT")
>par(mfrow = c(1,1))
>plot(dates, ens.mean, ylim = range(spatialMean), ty = 'l', ylab = "Spatial Mean", xlab = "time")
>polygon(x = c(dates, rev(dates)), y = c(apply(spatialMean, MARGIN = 1, FUN = min, na.rm = TRUE), >rev(apply(spatialMean, MARGIN = 1, FUN = max, na.rm = TRUE))), border = "transparent", col = rgb(0,0,1,.4))
>lines(dates, spatialMeanSim, col = "red")
```

![Fig11:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/BC_spread.png)

**5** Extend the previous analysis to the multi-member case.

```rout
# We can consider a multi-member forecast: loading the test/control period
>prd <- loadECOMS(dataset = "CFSv2_seasonal_16", var = "tas", members = 1:9, lonLim = c(-15,35), latLim = c(32, 75), season = c(12,1,2), years = 1991:2000, leadMonth = 3, time = "DD")
# Function plotMeanField let us to draw all the members in a same figure:
>plotMeanField(prd, multi.member = TRUE)
```
![Fig12:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/member_train.png)

The multi-member approach let us to analyze the skill of the raw forecast and compare it with the skill obtained when the bias correction is applied. To this aim we can use the tercilePlot function:
```rout
# In the case of the temperature these are the methods available:
>prd1 <- biasCorrection (obs, prd, prd, method = "unbiasing")# bias
>prd2 <- biasCorrection (obs, prd, prd, method = "qqmap")# qq-mapping
>prd3 <- isimip(obs, prd, prd)# isimip
# This is a plot that performs the mean of all stations
>tercilePlot(prd, obs = obs)# Raw skill
```
![Fig13:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/tercilePlot_raw.png)
```rout
>tercilePlot(prd1, obs = obs)
```
![Fig14:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/tercilePlot_bc_unbiasing.png)
<!---
```rout
>tercilePlot(prd2, obs = obs)
```
![Fig15:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/tercilePlot_bc_qqmap.png)
```rout
>tercilePlot(prd3, obs = obs)
```
![Fig16:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/tercilePlot_bc_isimip.png)
-->

We apply the correction in the test period and plot the different members:

```rout
# Loading an unobserved periods of the simulation:
sim <- loadECOMS(dataset = "CFSv2_seasonal_16", var = "tas", members = 1:9, lonLim = c(-15,35), latLim = c(32, 75), season = c(12,1,2), years = 2001:2010, leadMonth = 3, time = "DD")
plotMeanField(sim, multi.member = TRUE)
```
![Fig17:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/member_test.png)
```rout
# In the case of the temperature these are the methods available:
sim1 <- biasCorrection (obs, prd, sim, method = "unbiasing")# bias
plotMeanField(sim1, multi.member = TRUE)
```
![Fig18:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/member_bc_unbiasing.png)
<!---
```rout
sim2 <- biasCorrection (obs, prd, sim, method = "qqmap")# qq-mapping
plotMeanField(sim2, multi.member = TRUE)
```
![Fig19:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/member_bc_qqmap.png)
```rout
sim3 <- isimip(obs, prd, sim)# isimip
plotMeanField(sim3, multi.member = TRUE)
```
![Fig20:bcSpread](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_bias_correction/member_bc_isimip.png)
-->

<!---
![Fig2:qqplots](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/qqplots.png)
![Fig3:climatologies](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/maps_clim.png)
![Fig4:deltas](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_bias_correction/maps_delta.png)
**5** Analyze the differences between the uncorrected and adjusted forecast considering several members. What is the effect of the bias correction in the spread of the multi-member forecast?
-->

**Key points:** Identify the effect of the different bias correction techniques and point out their main advantages and shortcomings.

# DEMO: Downscaling of minimum daily winter temperature for a GSN station near Madrid (Spain)

## 1. Introduction

The analog method was introduced in the field of atmospheric science by Lorenz (1969). It is a simple and powerful downscaling technique which assumes that similar (or analog) atmospheric patterns **_X_** over a given region lead to similar local meteorological outcomes **_Y_**_s_ for a particular location or set of locations _s_. In this example, **_Y_** = {_tasmin_} (i.e. minimum -daily- surface temperature); note that boldface is used for vectors. 

This assumption provides a simple algorithm to downscale the local occurrence of the variables of interest **_Y_**_si_ from a given atmospheric pattern **X**_i_ (e.g. from the _i-th_ daily projection of a GCM). The local occurrence is estimated from the historical daily occurrences **Y**_s_**_a_**_(i)_ in a set of "analog dates" _**a**(i)_ within a calibration period (1991–2000 in this example). Under the _perfect prognosis_ approach, the atmospheric patterns in the calibration period are built using a reanalysis dataset and, hence, the analog dates correspond to those historical days with atmospheric reanalysis patterns closest to **_X_**_i_.

In particular, in this example we will apply the deterministic nearest neighbor method (e.g. Cubasch _et al._ 1996; Gutiérrez _et al._ 2013; Bedia _et al._ 2013), by which only the closest analog (in the sense of the Euclidean distance) is considered. Then, **_Y_**_si_ = **Y**_s_**_a_**_(i)_ and, hence, both the spatial and inter-variable (or physical) dependence structure of the observational data is preserved in the downscaled series. However, other approaches are possible, as for instance the random selection of one neighbour from the _k_-nearest, where _k_ is a user-defined number of closest neighbours to be retained, or the assignation of their mean value (see the function's help for more details).

## 2. Aim of the demo

The aim of this example is to obtain a downscaled time series for a weather station in Madrid (Spain) for the period 2001-2010 building upon the observed time series for the period 1991-2000, using the analog implementation in `downscaleR`. In this example, the NCEP reanalusis data will be used both in the calibration and in the projection steps, although note that once the analogs are trained with the reanalysis, the projections could be done using for instance a GCM. To illustrate this, in the second part of the practice an example of downscaling is done with a seasonal forecast model. 

All the required data for the first part of the practice are included in the built-in datasets in the downscaleR library, although note that NCEP data can be also accessed via the [ECOMS User Data Gateway](http://meteo.unican.es/ecoms-udg) using the `loadECOMS` interface of the `ecomsUDG.Raccess` package.

The example will be done on the Iberian Peninsula. The example is based on previous research in this region on the performance of different downscaling methods by Gutiérrez _et al._ 2013. Thus, the selection of spatial domain and predictors is based on their findings.

## 2.1. Key inputs (nomenclature in Gutiérrez et al 2013 indicated in boldface, for reference - [link to article](http://www.meteo.unican.es/files/pdfs/2012_Gutierrez_JC.pdf)):
* Predictand: Minimum surface daily temperature (tasmin) from GSN station data in Madrid (Spain)
* Target season: Boreal winter (DJF)
* Calibration (training) period: 1991-2000
* Test period: 2001-2010
* Domain of analysis: 11ºW, 5ºE and 35ºN 46ºN (**domain Z6**, Fig. 1)
* Combination of predictors: sea-level pressure (psl) and mean surface temperature (tas) (**Pattern P5**, Table 2)
* Downscaling method: Deterministic nearest neighbour analogs (**method M1a**, Table 3)

## 3. Demo

### 3.1. Loading observation data (predictand)

To find out the directory containing the observations, simply type:

```R
library(downscaleR)
gsn <- file.path(find.package("downscaleR"), "datasets/observations/GSN_Iberia")
```

[stationInfo](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data#obtaining-a-quick-overview-of-the-dataset) provides a quick overview of the dataset:

```R
stationInfo(gsn)
```
 will return:

```rout
[2014-09-01 09:58:37] Doing inventory ...
[2014-09-01 09:58:37] Done.
    stationID longitude latitude altitude                location WMO_Id Koppen.class
1 SP000008027   -2.0392  43.3075      251 SAN SEBASTIAN - IGUELDO   8027          Cfb
2 SP000008181    2.0697  41.2928        4    BARCELONA/AEROPUERTO   8181          Csa
3 SP000008202   -5.4981  40.9592      790    SALAMANCA AEROPUERTO   8202          BSk
4 SP000008215   -4.0103  40.7806     1894             NAVACERRADA   8215          Csb
5 SP000008280   -1.8631  38.9519      704     ALBACETE LOS LLANOS   8280          BSk
6 SP000008410   -4.8458  37.8442       90      CORDOBA AEROPUERTO   8410          Csa
```

In particular, we see that the Navacerrada station is the fourth in the dataset (code = "SP000008215"), and from the [data inventory](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data#obtaining-a-quick-overview-of-the-dataset) that minimum temperature is here termed "tmin". There are different options for [loading arbitrary stations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data#loading-station-data) from a dataset. In this case we are interested in loading just one single station, located near Madrid and called "Navacerrada". The easiest approach is to provide an (approximated) coordinate to Madrid (-3.7E,40.42N), and the function will return the closest station to the given point. Alternatively, it is also possible to retrieve the station from its code (safer in case there are other stations in the proximity that may be confounded):

```R
obs <- loadStationData(dataset = gsn, var = "tmin", stationID = "SP000008215", season = c(12,1,2), years = 1991:2000, tz = "GMT")
```

### 3.2. Loading calibration data (predictors)

The set of predictors (_a.k.a._ atmospheric pattern) **P5** is next loaded for the training period. A single variable for a specific spatiotemporal domain is what we term a _field_ in `downscaleR` terminology. In this case, for the same spatio-temporal domain we are loading two different variables, that can be merged together forming a _multifield_. A multifield can be loaded from a given dataset using the [loadMultiField](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets#loading-multifields) function, that takes care of regridding to ensure the spatial matching of the different input fields. (NOTE: it is also possible to load the different fields sepparately and then join them using the multifield constructor [makeMultiField](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets#creating-a-multifield-from-existing-fields).

This is the path to the built-in NCEP dataset:

```R
ncep <- file.path(find.package("downscaleR"), "datasets/reanalysis/Iberia_NCEP/Iberia_NCEP.ncml")
```

The [data inventory](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets#obtaining-an-overview-of-the-dataset) provides a quick overview of the dataset characteristcs. In particular, we are interested in the variables of the atmospheric pattern P5 (mean surface temperature and sea-level pressure) whose standard names are "tas" and "psl" respectively, as indicated in the vocabulary (see `help("vocabulary")` for details). These variables are termed "2T" and "SLP" in the original dataset:

```R
ncep.inv <- dataInventory(ncep)
names(ncep.inv)
```
will return the names of the variables in the dataset:

```rout
[1] "Z"   "T"   "Q"   "2T"  "SLP" "pr" 
```
The nomenclature between the standard naming convention of the vocabulary and the dataset naming is given by the dictionary, that can be accessed at this location:

```R
dictionary.ncep <- file.path(find.package("downscaleR"), "datasets/reanalysis/Iberia_NCEP/Iberia_NCEP.dic")
```

As the dictionary is in the same location than the dataset, it is enough with specifying the argument `dictionary = TRUE` to make use of it (the default option), and the function will perform all the necessary transformations to return the standard variables, as defined in the vocabulary:

```R
pred <- loadMultiField(ncep, vars = c("tas","psl"), lonLim = c(-11,5), latLim = c(35,46), season = c(12,1,2), years = 1991:2000)
# This is how the multifield looks like:
plotMeanField(pred)
```

![Fig1:predictors](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_analogs/predictors_multifield.png)


### 3.3. Loading test data 

In this case, we are also using NCEP as test data, but considering the test period 2001-2010. Therefore, the test multifield is loaded as previously shown, but changing accordingly the value of the `years` argument:

```R
test <- loadMultiField(ncep, vars = c("tas","psl"), lonLim = c(-11,5), latLim = c(35,46), season = c(12,1,2), years = 2001:2010)
```

### 3.4. Principal Components and EOFs

It is a standard practice in atmospheric science to apply principal component analysis (PCA, _a.k.a._ EOF analysis) to the predictors, eliminating the large amount of redundant information while minimizing the loss of variability, being therefore an efficient technique for reduction of data dimensionality (see e.g. Benestad 2008 for some worked examples).

Thus, instead of using the raw multifield loaded as predictor (which is also possible), we will perform a previous PCA on it. In this example, we will retain the PCs explaining the 99% of the variability of each field (although note that it is also possible to retain all PCs, or a user-defined number of them: type `help("prinComp")` for details).

```R
pca.pred <- prinComp(pred, v.exp = .99)
```

The main spatial modes after the PCA can be visually inspected using the `plotEOF` function. For instance, for sea-level pressure these are all the EOFs obtained:

```R
plotEOF(pca.pred, "psl")
```
![Fig2:EOFs_psl](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_analogs/eofs_psl.png)

### 3.5. Downscaling

The analog method is applied to the above datasets. The arguments follow the order observations > predictors > test data. Further additional arguments control the different options of the analog construction, but the default values are ok for this example (type `help("analogs")` for more details):

```R
output <- analogs(obs, pca.pred, test)
```

The structure of the output is similar to that of the input observations, but the attributes in the Data element indicate that this is the output of an analog downscaling, and that the test data correspond to NCEP (note that the value of the last attribute depends on the user machine, as dataset is locally stored):

```R
attributes(output$Data)
```
will return the following attributes info:

```rout
$dimensions
[1] "time"    "station"

$`downscaling:method`
[1] "analogs"

$`downscaling:simulation_data`
[1] "/home/user/R/i686-pc-linux-gnu-library/3.1/downscaleR/datasets/reanalysis/Iberia_NCEP/Iberia_NCEP.ncml"
```

### 3.6. Validation of results

It is not the aim of this demo to show a full validation procedure, but just to show a brief comparison of the downscaled series versus the actual series. To this aim, we load the validation data from the GSN dataset for the test period:

```R
val <- loadStationData(dataset = gsn, var = "tmin", stationID = "SP000008215", season = c(12,1,2), years = 2001:2010, tz = "GMT")
```      

The following lines make a basic comparison of the observed and downscaled time series for the validation period, generating the next figure:

```R
# The test period is coerced to a POSIXlt class object to define the temporal dimension
test.period <- as.POSIXlt(val$Dates$start, tz = "GMT")
# Partition the graphic window into two
par(mfrow=c(2,1))
# Panel a
plot(test.period, output$Data, ty = 'l', ylab = "tasmin")
lines(test.period, val$Data, col = "red", lty = 2)
legend("topleft", c("Observed", "Downscaled"), lty = c(1,2), col = c(1,2))
# Panel b
plot(val$Data, output$Data, asp = 1, ylab = "Observed", xlab = "Downscaled", col = "blue")
lm1 <- lm(val$Data ~ output$Data)
abline(reg = lm1, col = "red")
r2 <- round(summary(lm1)$adj.r.squared, 2)
bias <- round(mean(output$Data - val$Data, na.rm = TRUE), 2)
mtext(paste("Rsq =", r2, " / bias = ", bias))
# Reset the graphic device
par(mfrow=c(1,1))
```

![Fig3:validation](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_analogs/validation.png)



## 4. References
1. Bedia, J., Herrera, S., Martín, D.S., Koutsias, N., Gutiérrez, J.M. (2013). Robust projections of Fire Weather Index in the Mediterranean using statistical downscaling. Clim. Change 120, 229–247. 
2. Benestad RE, Hanssen-Bauer I, Chen D (2008) Empirical-Statistical Downscaling, 1st edn. World
Scientific Publishing, Singapore
3. Cubasch U, von Storch H, Waszkewitz J, Zorita E (1996) Estimates of climate change in Southern
Europe derived from dynamical climate model output. Clim. Res. 7:129–149
4. Gutiérrez J, San-Martín D, Brands S, Manzanas R, Herrera S (2012) Reassessing statistical downscaling techniques for their robust application under climate change conditions. J. Clim. 26, 171–188.
5. Lorenz E (1969) Atmospheric predictability as revealed by naturally occurring analogues. J. Atmos.
Sci. 26:636–646



***
# PRACTICE: Downscaling 2-month ahead System4 hindcast predictions for maximum summer temperature in a set of GSN station in the Iberian Peninsula

## Learning goals:
The goal of this practice is to become familiar with the classical data handling steps involved in typical downscaling exercises, in particular:
 * Loading data of various types from local and remote locations using the downscaleR and ecomsUDG.Raccess tools to this aim
 * Application of a downscaling method (analogs)
 * Manipulation of climate data classes in downscaleR: creation of multifields, pre-processing of predictors, EOF analysis, re-gridding...
 * Visualization of the downscaled forecast skill and basic assessment of the quality of the predictions


## Aim of the practice

During the practice we will perform analog downscaling of the System4 seasonal forecast of summer (JJA) maximum surface temperature on six weather stations of the GSN network in Spain. NCEP reanalysis data will be used for training the model and then we will perform the test on the S4 data. To this aim, we will access the ECOMS User Data Gateway for loading both predictors and test data, while the predictand (weather station data) will be obtained from the built-in dataset included in the `downscaleR` package. To undertake the practice, you will need to obtain some data from [the paper used in the previous demo](http://www.meteo.unican.es/files/pdfs/2012_Gutierrez_JC.pdf).

### Data needed and methods:
* Predictands: Max daily surface temperature. GSN station data of Spanish stations (buit-in data in downscaleR library).
* Predictors: Atmospheric pattern **P5** in the reference paper (see Tables 1 and 2). Load data from ECOMS-UDG. Use the 10 first Principal Components
* Spatial domain: Domain **Z6** in the reference article (approximated) 
* Test data: All members from System4 seasonal forecast (15 members). Forecast lead month = 2 (i.e., April run)
* Target season: Boreal summer (JJA)
* Training period: 1991-2000
* Test period: 2001-2010
* Downscaling method: **M1c** (Table 3)
* Validation: multimember skill assessment by means of a plot of terciles (type `help("tercilePlot")`)
* **Extra**: If the practice is successfully accomplished and you have still some extra time, repeat the exercise using as predictand the gridded dataset WFDEI instead of the GSN stations, for the same spatial domain. 

## Practice steps:

1- Load all the GSN stations within the domain of analysis for the calibration period and the target season using the appropriate arguments of the `loadStationData` function. Explore the structure of the object returned and retrieve some key information like the station names and their codes, their altitude... Also, plot the annual time series for both stations (Note: you don't need to replicate exactly the example plot below).

<!---
```R
# Load station data
gsn <- file.path(find.package("downscaleR"), "datasets/observations/GSN_Iberia")
obs <- loadStationData(dataset = gsn, var = "tmax", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 1991:2000, tz = "GMT")
# Plotting of annual time series
yrs <- getYearsAsINDEX(obs)
plot.data <- sapply(1:ncol(obs$Data), function(x) {tapply(obs$Data[ ,x], INDEX = yrs, FUN = mean, na.rm = TRUE)})
colnames(plot.data)  <- obs$Metadata$station_id
plot(unique(yrs), plot.data[ ,1], ylim = c(floor(min(plot.data)) - 5, ceiling(max(plot.data))), ty = "b", ylab = "tasmax", xlab = "year")
for (i in 2:ncol(plot.data)) {
      lines(unique(yrs), plot.data[ ,i], col = i, ty = 'b')
}
legend("bottom", colnames(plot.data), col = 1:6, pch = 21, ncol = 2)
title("Mean maximum temperature summer (JJA)")
```
-->

![Fig1-p:ts_tasmax](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/tasmax_annual_series.png)


2- Load the predictors from the ECOMS User Data Gateway, considering again the domain of analysis, the target season and the calibration period. Explore the returned objects and make a visualization of each field.

<!---
```R
library(ecomsUDG.Raccess) # Load the ecomsUDG.Raccess package
loginECOMS_UDG("user", "password") # Login with your personal username and password
psl.ncep <- loadECOMS(dataset = "NCEP", var = "psl", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 1991:2000, time = "DD")
tas.ncep <- loadECOMS(dataset = "NCEP", var = "tas", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 1991:2000, time = "DD")
# Plotting fields:
par(mfrow = c(1,2))
plotMeanField(psl.ncep)
plotMeanField(tas.ncep)
par(mfrow = c(1,1))
# Note the different grids of temperature and pressure!
```
-->

![Fig2-p:predictor_fields](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/fields_predictors.png)

3- Join the predictors loaded to create a multifield. Note that their grids have different resolution, so prior to multifield creation you will need to perform a re-gridding...

<!---
```R
psl.ncep2 <- interpGridData(psl.ncep, getGrid(tas.ncep))
mf <- makeMultiField(psl.ncep2, tas.ncep)
plotMeanField(mf)
```
-->

![Fig3-p:predictor_multifield](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/multifield_predictors.png)

4- Perform the PCA on the calibration data (remember: retain just the first 10 PCs).
 
<!---
```R
pred.pca <- prinComp(mf, n.eofs = 10)
```
>--

5- Load the test data. Make a visualization of the predictors and create a multifield using the same grid as the predictors.

```R
psl.s4 <- loadECOMS(dataset = "System4_seasonal_15", var = "psl", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 2001:2010, time = "DD", leadMonth = 2)
tas.s4 <- loadECOMS(dataset = "System4_seasonal_15", var = "tas", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 2001:2010, time = "DD", leadMonth = 2)
# Example: visualization of a multimember
plotMeanField(psl.s4, multi.member = TRUE)
```
![Fig4-p:multimember_psl](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/psl_multimember.png)

<!---
```R
# Regridding to match predictors grid
psl.s4.2 <- interpGridData(psl.s4, new.grid = getGrid(mf))
tas.s4.2 <- interpGridData(tas.s4, new.grid = getGrid(mf))
# Multifield creation
mf.test <- makeMultiField(psl.s4.2, tas.s4.2)
```
-->

6- Perform the downscaling (remember: method M1c).

<!---
```R
an <- analogs(obs = obs, pred = pred.pca, sim = mf.test, n.neigh = 15, sel.fun = "random")
```
-->

7- Load the validation data.

<!---
```R
val <- loadStationData(dataset = gsn, var = "tmax", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 2001:2010, tz = "GMT")
```
-->

8- Visualize the downscaled forecast skill using the ```tercilePlot``` function.

<!---
```R
# This is a plot that performs the mean of all stations
tercilePlot(an, obs = val
# This example enables the visualization of results for a particular station (e.g. Barcelona):
tercilePlot(an, obs = val, stationId = "SP000008181")
title("Barcelona")
```
-->

![Fig5-p:cofinogram_bcn](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/cg_bcn.png)

***
**Extended practice**
The next steps are optional once the previous steps have been accomplished.

9- Load the gridded observational dataset WFDEI and visualize it.

<!---
```R
gridded.obs <- loadECOMS(dataset = "WFDEI", var = "tasmax", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 1991:2000)
plotMeanField(gridded.obs)
```
-->

![Fig6-p:tasmax_wfdei](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/tasmax_wfdei.png)


10- Do the downscaling using the same predictors as before, and applying the method **M1a** of the reference paper (Table 3).

<!---
```R
an.wfdei <- analogs(obs = gridded.obs, pred = pred.pca, sim = mf.test, n.neigh = 1)
```
-->

11- Visualize the skill of the downscaled forecast. 

<!---
```R
tercilePlot(an.wfdei, gridded.val)
```

![Fig7-p:cg1](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/cg_1.png)

12- Compare the skill of the downscaled forecast with the skill of the raw forecast. What can you say about the added value of downscaling in this example?


```R
# First the raw forecast data of tasmax are loaded
S4.forecast.raw <- loadECOMS(dataset = "System4_seasonal_15", var = "tasmax", lonLim = c(-11,5), latLim = c(35,46), season = 6:8, years = 2001:2010, time = "DD", leadMonth = 2)
tercilePlot(S4.forecast.raw, gridded.val)
```


![Fig8-p:cg2](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/cg_2.png)
-->

13- Calculate the mean bias of the downscaled output with regard to the validation data. Do it for each member sepparately and then plot a map of the mean multimember bias.

<!---
```R
# Spatial mean of the observations, used as the reference
attr(gridded.val$Data, "dimensions") # returns the following vector: "time" "lat"  "lon" 
obs <- apply(gridded.val$Data, MARGIN = c(2,3), FUN = mean, na.rm = TRUE)
# These are the dimensions of the data array
dimNames <- attr(an.wfdei$Data, "dimensions") # returns the following vector: "member" "time"   "lat"    "lon"   
# This is the index position of the dimension "member"
ens.dim.index <- grep("member", dimNames)
# Number of members:
n.mem <- dim(an.wfdei$Data)[ens.dim.index]
# This function computes the bias of each downscaled member w.r.t. the reference
bias.list <- lapply(1:n.mem, function(x) {
      # This step selects the data from the member x
      mem.data <- asub(an.wfdei$Data, idx = x, dims = ens.dim.index)      
      # This step calculates the spatial mean
      pred <- apply(mem.data, MARGIN = c(2,3), FUN = "mean", na.rm = TRUE)
      return(pred - obs)
})
names(bias.list) <- paste("Member", 1:15, sep = "_")
# 'bias.list' is a list of bias objects
mean.bias <- sapply(1:length(bias.list), function(x) mean(bias.list[[x]], na.rm = TRUE))
# Plot of mean bias by members
barplot(mean.bias, names.arg = names(bias.list), las = 2, main = "Mean bias of different members", ylab = "deg-C")
```
-->

![Fig9-p:barplot](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/barplot_bias.png)

<!---
```R
# Now the spatial mean bias is computed by binding all members along a new dimension
require(abind) # used to bind data arrays along selected dimensions
bias.array <- do.call("abind", c(bias.list, along = -1))
# And computing the mean along the lon/lat dimensions
mean.spatial.bias <- apply(bias.array, MARGIN = c(3,2), FUN = mean)
require(fields) # used for 'image.plot'
image.plot(gridded.val$xyCoords$x, gridded.val$xyCoords$y, mean.spatial.bias, asp = 1, xlab = "lon", ylab = "lat")
world(add = TRUE)
title("Mean multimember hindcast bias")
```
-->

![Fig10-p:biasmap](http://www.meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/PRACTICE_analogs/bias_map2.png)


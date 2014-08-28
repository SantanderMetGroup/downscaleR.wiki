# Downscaling of minimum daily winter temperature for a GSN station in Madrid (Spain)

## Introduction

The analog method was introduced in the field of atmospheric science by Lorenz (1969). It is a simple and powerful downscaling technique which assumes that similar (or analog) atmospheric patterns **_X_** over a given region lead to similar local meteorological outcomes **_Ys_** for a particular location or set of locations _s_. In this example, **_Y_** = {_tasmin_} (i.e. minimum -daily- surface temperature); note that boldface is used for vectors. This assumption provides a simple algorithm to downscale the local occurrence of the variables of interest _**Y**_si_ from a given atmospheric pattern **X**_i_ (e.g. from the _i-th_ daily projection of a GCM). The local occurrence is estimated from the historical daily occurrences **Y**_s_**a**_(i)_ in a set of "analog dates" _**a**(i)_ within a calibration period (1991–2000 in this example). Under the _perfect prognosis_ approach, the atmospheric patterns in the calibration period are built using a reanalysis dataset and, hence, the analog dates correspond to those historical days with atmospheric reanalysis patterns closer to **_X_**_i_.

In particular, in this example we will apply the deterministic nearest neighbor method (Zorita _et al._ 1995; Cubasch _et al._ 1996; Gutiérrez _et al._ 2013), by which only the closest analog (in the sense of the Euclidean distance) is considered. Then, _**Y**_si_ = **Y**_s_**a**_(i)_ and, hence, both the spatial and inter-variable (or physical) dependence structure of the observational data is preserved in the downscaled series. However, other approaches are possible, as for instance the random selection of one neighbour from the _k_-nearest -wher _k_ is a user-defined number of closest neighbours to be retained- or the assignation of their mean value (see the function's help for more details).

## Aim of this demo

The aim of this example is to obtain a downscaled time series for a weather station in Madrid (Spain) for the period 2001-2010 building upon the observed time series for the period 1991-2000, using the analog implementation in `downscaleR`. In this example, the NCEP reanalusis data will be used both in the calibration and in the projection steps, although note that once the analogs are trained with the reanalysis, the projections could be done using for instance a GCM. To illustrate this, in the second part of the practice an example of downscaling is done with a seasonal forecast model. 

All the required data for the first part of the practice are included in the built-in datasets in the downscaleR library, although note that NCEP data can be also accessed via the [ECOMS User Data Gateway](http://meteo.unican.es/ecoms-udg) using the `loadECOMS` interface of the `ecomsUDG.Raccess` package.

The example will be done on the Iberian Peninsula. The example is based on previous research in this region on the performance of different downscaling methods by Gutiérrez _et al._ 2013 ([link to article](http://www.meteo.unican.es/files/pdfs/2012_Gutierrez_JC.pdf)). Thus, the selection of spatial domain and predictors is based on their findings.

### Key inputs (nomenclature in Gutiérrez et al 2013 indicated in boldface, for reference):
* Predictand: Minimum surface daily temperature (tasmin) from GSN station data in Madrid (Spain)
* Target season: Boreal winter (DJF)
* Calibration (training) period: 1991-2000
* Test period: 2001-2010
* Domain of analysis: 11ºW, 5ºE and 35ºN 46ºN (**domain Z5**, Fig. 1)
* Combination of predictors: sea-level pressure (psl) and mean surface temperature (tas) (**Pattern P5**, Table 2)
* Downscaling method: Deterministic nearest neighbour analogs (**method M1a**, Table 3)

## Demo

### Loading observation data (predictand)

To find out the directory containing the observations, simply type:

```rout 
> gsn.data.dir <- file.path(find.package("downscaleR"), "datasets/reanalysis/Iberia_NCEP/Iberia_NCEP.ncml")
```

The data inventory provides a quick overview of the dataset:

```rout
> di <- dataInventory(gsn)
> str(di)
List of 3
 $ Stations     :List of 4
  ..$ station_id    : chr [1:6] "SP000008027" "SP000008181" "SP000008202" "SP000008215" ...
  ..$ LonLatCoords  : num [1:6, 1:2] -2.04 2.07 -5.5 -4.01 -1.86 ...
  .. ..- attr(*, "dimnames")=List of 2
  .. .. ..$ : chr [1:6] "SP000008027" "SP000008181" "SP000008202" "SP000008215" ...
  .. .. ..$ : chr [1:2] "lon" "lat"
  ..$ times         :List of 3
  .. ..$ startDate: POSIXlt[1:1], format: "1979-01-01"
  .. ..$ endDate  : POSIXlt[1:1], format: "2012-12-31"
  .. ..$ timeStep :Class 'difftime'  atomic [1:1] 24
  .. .. .. ..- attr(*, "units")= chr "hours"
  ..$ other.metadata:List of 4
  .. ..$ altitude    : int [1:6] 251 4 790 1894 704 90
  .. ..$ location    : chr [1:6] "SAN SEBASTIAN - IGUELDO" "BARCELONA/AEROPUERTO" "SALAMANCA AEROPUERTO" "NAVACERRADA" ...
  .. ..$ WMO_Id      : int [1:6] 8027 8181 8202 8215 8280 8410
  .. ..$ Koppen.class: chr [1:6] "Cfb" "Csa" "BSk" "Csb" ...
 $ Variables    :'data.frame':	4 obs. of  4 variables:
  ..$ variable    : Factor w/ 4 levels "precip","tmax",..: 1 4 2 3
  ..$ longname    : Factor w/ 4 levels "maximum daily temperature",..: 4 3 1 2
  ..$ unit        : Factor w/ 2 levels "0.1 degC","0.1 mm": 2 1 1 1
  ..$ missing.code: Factor w/ 1 level "NaN": 1 1 1 1
 $ Summary.stats: NULL
```

In particular, we see that the Navacerrada station is the fourth in the dataset (code = "SP000008215"), and that minimum temperature is here termed "tmin". There are different options for loading arbitrary stations. In this case we are interested in loading just one single station, located near Madrid and called "Navacerrada". The easiest approach is to provide an (approximated) coordinate to Madrid (-3.7E,40.42N), and the function will return the closest station to the given point. Alternatively, it is also possible to retrieve the station from its code (safer in case there are other stations in the proximity that may be confounded):


> obs <- loadStationData(dataset = gsn, var = "tmin", stationID = "SP000008215", season = c(12,1,2), years = 1991:2000, tz = "GMT")
[2014-08-28 11:39:39] Loading data ...
[2014-08-28 11:39:39] Retrieving metadata ...
[2014-08-28 11:39:40] Done.
> str(obs)
List of 5
 $ Variable:List of 1
  ..$ varName: chr "tmin"
 $ Data    : num [1:903, 1] -5.4 -0.6 -0.2 -1.8 2.6 -1 -0.8 -7 -9.4 -7.6 ...
  ..- attr(*, "dimensions")= chr [1:2] "time" "station"
 $ xyCoords: num [1, 1:2] -4.01 40.78
  ..- attr(*, "dimnames")=List of 2
  .. ..$ : chr "SP000008215"
  .. ..$ : chr [1:2] "longitude" "latitude"
 $ Dates   :List of 2
  ..$ start: chr [1:903] "1990-12-01 00:00:00 GMT" "1990-12-02 00:00:00 GMT" "1990-12-03 00:00:00 GMT" "1990-12-04 00:00:00 GMT" ...
  ..$ end  : chr [1:903] "1990-12-02 00:00:00 GMT" "1990-12-03 00:00:00 GMT" "1990-12-04 00:00:00 GMT" "1990-12-05 00:00:00 GMT" ...
 $ Metadata:List of 5
  ..$ station_id  : chr "SP000008215"
  ..$ altitude    : int 1894
  ..$ location    : chr "NAVACERRADA"
  ..$ WMO_Id      : int 8215
  ..$ Koppen.class: chr "Csb"
 ncep <- file.path(find.package("downscaleR"), "datasets/reanalysis/Iberia_NCEP/Iberia_NCEP.ncml")
#' multifield <- loadMultiField(ncep, vars = c("hus@@85000", "ta@@85000", "psl"), 
#'          dictionary = TRUE, lonLim = c(-10,5), latLim = c(35.5, 44.5), season = c(12,1,2),
#'          years = 1991:2010, new.grid = list(x = c(-10,5,1), y = c(35.5,44.5,1)))
#' plotMeanField(multifield)



## References
1. Benestad RE, Hanssen-Bauer I, Chen D (2008) Empirical-Statistical Downscaling, 1st edn. World
Scientific Publishing, Singapore
2. Cubasch U, von Storch H, Waszkewitz J, Zorita E (1996) Estimates of climate change in Southern
Europe derived from dynamical climate model output. Clim. Res. 7:129–149
3. Gutiérrez J, San-Martín D, Brands S, Manzanas R, Herrera S (2012) Reassessing statistical down-
scaling techniques for their robust application under climate change conditions. J. Clim. 26, 171–188.
4. Lorenz E (1969) Atmospheric predictability as revealed by naturally occurring analogues. J. Atmos.
Sci. 26:636–646
5. Zorita E, Hughes J, Lettemaier D, Von Storch H (1995) Stochastic characterization of regional
circulation patterns for climate model diagnosis and estimation of local precipitation. J. Clim.
8:1023–1042






# Obtaining a quick overview of the dataset

The function [dataInventory](https://github.com/SantanderMetGroup/downscaleR/blob/master/R/dataInventory.R) is intended for a quick overview of the data contained in the dataset. In the case of stations data, the main argument to be provided is the path to the directory where the dataset (_stations.txt_, _variables.txt_ and associated data) are stored (see [this link](https://github.com/SantanderMetGroup/downscaleR/wiki/Observation-Data-format) for details on station data format.)

For instance, this is a quick overview of the built-in dataset in the `downscaleR` package using `dataInventory`:

`
> di <- dataInventory("inst//datasets//observations//GSN_Iberia")
[2014-06-03 09:36:27] Doing inventory ...
[2014-06-03 09:36:27] Done.
`

The object loaded contains all the necessary information in order to make a call to the loading function `loadObservations`, including station codes, geolocation and details on the variable names, units ... \:

{{{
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
 $ Variables    :'data.frame':	3 obs. of  4 variables:
  ..$ variable    : Factor w/ 3 levels "precip","tmax",..: 1 3 2
  ..$ longname    : Factor w/ 3 levels "maximum daily temperature",..: 3 2 1
  ..$ unit        : Factor w/ 2 levels "0.1 degC","0.1 mm": 2 1 1
  ..$ missing.code: Factor w/ 1 level "NaN": 1 1 1
 $ Summary.stats: NULL
}}}



# Loading station data


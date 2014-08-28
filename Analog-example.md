# Downscaling of minimum daily winter temperature for a GSN station in Madrid (Spain)

## Introduction

The analog method was introduced in the field of atmospheric science by Lorenz (1969). It is a simple and powerful downscaling technique which assumes that similar (or analog) atmospheric patterns **_X_** over a given region lead to similar local meteorological outcomes **_Ys_** for a particular location or set of locations _s_. In this example, **_Y_** = {_tasmin_} (i.e. minimum -daily- surface temperature); note that boldface is used for vectors. This assumption provides a simple algorithm to downscale the local occurrence of the variables of interest _**Y**_si_ from a given atmospheric pattern **X**_i_ (e.g. from the _i-th_ daily projection of a GCM). The local occurrence is estimated from the historical daily occurrences **Y**_s_**a**_(i)_ in a set of "analog dates" _**a**(i)_ within a calibration period (1991–2000 in this example). Under the _perfect prognosis_ approach, the atmospheric patterns in the calibration period are built using a reanalysis dataset and, hence, the analog dates correspond to those historical days with atmospheric reanalysis patterns closer to **_X_**_i_.

In particular, in this example we will apply the deterministic nearest neighbor method (Zorita _et al._ 1995; Cubasch _et al._ 1996; Gutiérrez _et al._ 2013), by which only the closest analog (in the sense of the Euclidean distance) is considered. Then, _**Y**_si_ = **Y**_s_**a**_(i)_ and, hence, both the spatial and inter-variable (or physical) dependence structure of the observational data is preserved in the downscaled series. However, other approaches are possible, as for instance the random selection of one neighbour from the _k_-nearest -wher _k_ is a user-defined number of closest neighbours to be retained- or the assignation of their mean value (see the function's help for more details).

## Aim of the practice

The aim of this example is to obtain a downscaled time series for a weather station in Madrid (Spain) for the period 2001-2010 building upon the observed time series for the period 1991-2000, using the analog implementation in `downscaleR`. In this example, the NCEP reanalusis data will be used both in the calibration and in the projection steps, although note that once the analogs are trained with the reanalysis, the projections could be done using for instance a GCM. To illustrate this, in the second part of the practice an example of downscaling is done with a seasonal forecast model. 

All the required data for the first part of the practice are included in the built-in datasets in the downscaleR library, although note that NCEP data can be also accessed via the [ECOMS User Data Gateway](http://meteo.unican.es/ecoms-udg) using the `loadECOMS` interface of the `ecomsUDG.Raccess` package.

The example will be done on the Iberian Peninsula. The example is based on previous research in this region on the performance of different downscaling methods by Gutiérrez _et al._ 2013 ([link to article](http://www.meteo.unican.es/files/pdfs/2012_Gutierrez_JC.pdf)). Thus, the selection of spatial domain and predictors is based on their findings.

### Key inputs (nomenclature in Gutiérrez et al 2013 indicated in boldface, for reference):
* Predictand: Minimum surface daily temperature (tasmin) from GSN station data in Madrid (Spain)
* Domain of analysis: -11ºW, 5ºE and 35ºN 46ºN (**domain Z5**, Fig. 1)
* Combination of predictors: sea-level pressure (psl) and mean surface temperature (tas) (**Pattern P5**, Table 2)
* Downscaling method: Deterministic nearest neighbour analogs (**method M1a**, Table 3)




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






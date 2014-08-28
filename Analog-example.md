# Downscaling of minimum daily winter temperature for a GSN station in Madrid (Spain)

## Introduction

The analog method was introduced in the field of atmospheric science by Lorenz (1969). It is a simple and powerful downscaling technique which assumes that similar (or analog) atmospheric patterns **_X_** over a given region lead to similar local meteorological outcomes **_Ys_** for a particular location or set of locations _s_. In this example, **_Y_** = {_tasmin_} (i.e. minimum -daily- surface temperature); note that boldface is used for vectors. This assumption provides a simple algorithm to downscale the local occurrence of the variables of interest _**Y**_si_ from a given atmospheric pattern **X**_i_ (e.g. from the _i-th_ daily projection of a GCM). The local occurrence is estimated from the historical daily occurrences **Y**_s_**a**_(i)_ in a set of "analog dates" _**a**(i)_ within a calibration period (1991–2000 in this example). Under the _perfect prognosis_ approach, the atmospheric patterns in the calibration period are built using a reanalysis dataset and, hence, the analog dates correspond to those historical days with atmospheric reanalysis patterns closer to _**X**i_ .

PATRON5 Reassesing (SLP, T2M)
Gutierrez, J.M. et al, 2013. Reassessing Statistical downscaling techniques 
    for their robust application under climate change conditions.
    J. Clim. 26, 171–188. doi:10.1175/JCLI-D-11-00687.1


 The domain performing best for the analog method in Iberia is defined by the spatial window:
-11W, 5E and 35N 46N

 In this example, we will use the NCEP/NCAR reanalysis data and observations from one weather station
 in Madrid (Spain). All the required data are included in the built-in datasets in the downscaleR library, although
 note that NCEP data can be also accessed via the ECOMS UDG using the loadECMOS interface of the ecomsUDG.Raccess package.

 We will train the analogs method considering a 10-year time slice 



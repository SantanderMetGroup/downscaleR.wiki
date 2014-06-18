**Practice 1A.** Validating seasonal forecast (System4 vs ECA) focusing on a point of interest.

In this practice we will work at a point level, choosing a location of particular interest to analyze System4 seasonal forecasts. Details on different stations are given in
https://github.com/SantanderMetGroup/downscaleR/blob/master/inst/datasets/observations/GSN_Iberia/stations.txt 
**Tasks to be done:** 1) choosing a target season (e.g. MAM, i.e. 3:5), 2) loading the data using loadECOMS (https://meteo.unican.es/trac/wiki/EcomsUdg/RPackage/Examples/pointSelection) and loadStations, 3) obtaining seasonal mean/aggregated values, 4) plotting the observed and predicted inter-annual series, 5) validating the results (correlation, BSS for probabilistic-based tercile prediction).
**Key points: How to manage different members.**

**Practice 1B.** As practice 1A but for a region (System4 vs WFDEI) 
**Tasks to be done:** As in Task 1A, but considering also the re-gridding of predictions (System4 -> 0.75 deg) and observations (WFDEI -> 0.5 deg).
https://meteo.unican.es/trac/wiki/EcomsUdg/RPackage/Examples/continentalSelection
**Key points:** Validating spatial aggregated predictions or aggregating the valuation at a gridbox level.
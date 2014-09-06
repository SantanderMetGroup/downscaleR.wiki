# Perfect-prog downscaling

The so called _perfect prognosis_ approach (_aka_ perfect prog) is based on the use of observational data for both predictors and predictands in the training (calibration) stage. In the latter case, "observational" data is taken from different reanalysis projects, which assimilate day by day the available observations into the model space. Since different global models are used in the training and downscaled phases, large-scale circulation variables well represented by the global models are typically chosen as predictors in this approach. Variables directly influenced by the models' parameterizations and orography (e.g. precipitation, instability indices, etc.) are not considered suitable predictors in this approach. Therefore, one of the most time-consuming tasks for these methods is the screening of appropriate combinations of predictors for each particular predictand and region of study. This task is typically undertaken by cross-validating the performance of the different configurations using standard validation scores: accuracy measures, distributional similarity scores, inter-annual variability, trend matching scores, etc. As general recommendations, a number of aspects need to be carefully addressed when looking for suitable predictors for the perfect approach approach:

1. The predictors should account for a major part of the variability in the predictands
2. The links between predictors and predictands should be temporally stable/stationary and
3. The large–scale predictors must be realistically reproduced by the global climate model. For instance, predictors generally fulfilling these conditions for downscaling precipitation are sea–level pressure, humidity and geopotential.

### EOF analysis

It is common practice the application of data dimensionality techniques like principal component (EOF, empirical orthogonal functions) analysis. The use of EOFs ([see the example](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_demo#34-principal-components-and-eofs)) provides a number of advantages against the use of the raw predictors alone (Benestad, 2001; Gutiérrez et al., 2013), since it prevents from problems related to the multicollinearity of the spatial fields and also allows to filter-out high frequency variability which may not be properly linked to the local scale. Moreover, the typical spatial scale considered for the predictor fields vary according to the particular timescale. Large scale quasi hemispheric-like patterns are considered for monthly-seasonal timescales, whereas smaller domains (a few thousands of kilometres) are typically considered for daily applications (see, e.g. the analysis in Gutiérrez et al., 2004). Moreover, in the former case, ocean-derived variables (mainly SST) and climate oscillation indices (e.g. ENSO, NAO, AO, etc.) are additionally considered as predictors in some applications (see, e.g. Johansson et al., 1998). In **downscaleR**, the PCA/EOF analysis is undertaken by the `prinComp` function and related methods (`fieldFromPCs`, `plotEOF`...).


There is a wide variety of methods and techniques used in the context of perfect prog downscaling. A popular method widely used for its relative simplicity if the analogs approach. This is the only available method so far in **downscaleR**, but many more currently under development will be available in future releases.


## Analog method

The analog method was introduced in the field of atmospheric science by Lorenz (1969). It is a simple and powerful downscaling technique which assumes that similar (or analog) atmospheric patterns **_X_** over a given region lead to similar local meteorological outcomes **_Y_**_s_ for a particular location or set of locations _s_. In this example, **_Y_** = {_tasmin_} (i.e. minimum -daily- surface temperature); note that boldface is used for vectors. 

This assumption provides a simple algorithm to downscale the local occurrence of the variables of interest **_Y_**_si_ from a given atmospheric pattern **X**_i_ (e.g. from the _i-th_ daily projection of a GCM). The local occurrence is estimated from the historical daily occurrences **Y**_s_**_a_**_(i)_ in a set of "analog dates" _**a**(i)_ within a calibration period (1991–2000 in this example). Under the _perfect prognosis_ approach, the atmospheric patterns in the calibration period are built using a reanalysis dataset and, hence, the analog dates correspond to those historical days with atmospheric reanalysis patterns closest to **_X_**_i_.

In particular, in [this demo](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_demo#1-aim-of-this-demo) we apply the deterministic nearest neighbor method (e.g. Cubasch _et al._ 1996; Gutiérrez _et al._ 2013; Bedia _et al._ 2013), by which only the closest analog (in the sense of the Euclidean distance) is considered. Then, **_Y_**_si_ = **Y**_sa(i)_ and, hence, both the spatial and inter-variable (or physical) dependence structure of the observational data is preserved in the downscaled series. However, other approaches are possible, as for instance the random selection of one neighbour from the _k_-nearest, where _k_ is a user-defined number of closest neighbours to be retained ([see an example](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_practice)), or the assignation of their mean value (see the function's help for more details).

***

# References
1. Bedia, J., Herrera, S., Martín, D.S., Koutsias, N., Gutiérrez, J.M. (2013). Robust projections of Fire Weather Index in the Mediterranean using statistical downscaling. Clim. Change 120, 229–247. 
2. Benestad, R.E. (2001). A comparison between two empirical downscaling strategies, Int J Climatol, 21, 16451668.
3. Benestad RE, Hanssen-Bauer I, Chen D (2008) Empirical-Statistical Downscaling, 1st edn. World
Scientific Publishing, Singapore
4. Cubasch U, von Storch H, Waszkewitz J, Zorita E (1996) Estimates of climate change in Southern
Europe derived from dynamical climate model output. Clim. Res. 7:129–149
5. Gutiérrez J., San-Martín D., Brands S., Manzanas R., Herrera S. (2012). Reassessing statistical downscaling techniques for their robust application under climate change conditions. J Clim 26, 171–188.
6. Gutiérrez, J.M., Cofiño, A.S., Cano, R. and Rodríguez, M.A. (2004). Clustering Methods for Statistical Downscaling in Short-Range Weather Forecasts, Monthly Weather Review, 132, 2169–2183
7. Johansson, K.E., Barnston, A., Saha, S. and van den Dool, H. (1998). On the Level and Origin of Seasonal Forecast Skill in Northern Europe, J Atmos Sci, 55, 103–127
8. Lorenz E (1969) Atmospheric predictability as revealed by naturally occurring analogues. J. Atmos.
Sci. 26:636–646


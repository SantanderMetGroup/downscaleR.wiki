
This is a worked example of the application of several bias correction methods. In order to show the way in which each method operates, in the next examples the correction is applied considering the same period for the train and test data (1991-2000), however, usually RCM or GCM are used for test.

The example will be done on the NCEP/NCAR Reanalysis 1 dataset, for the Igueldo station (San Sebastian - Spain) of the VALUE station dataset.

Instead of a single station, the observations might be multiple stations or gridded data. 


```r
# If we have not installed the "devtools" library we should do it:
# install.packages("devtools")
# library(devtools)
# Installing the downscaleR R-package
# devtools::install_github(c("SantanderMetGroup/downscaleR.java@stable","SantanderMetGroup/downscaleR@stable"))
library(downscaleR)
```

###Data

With the purpose of running simple examples and illustrating the functionalities of downscaleR, several R-data objects are available in the package. This data is originally loaded with the `loadeR` package (an R package for climate data access and manipulation) that can be installed also from its [GitHub repository](https://github.com/SantanderMetGroup/loadeR) (for more information go to the [wiki of loadeR](https://github.com/SantanderMetGroup/loadeR/wiki)).

####Observations

In this example we will bias correct winter precipitation and mean temperature for the Igueldo station, using as observations data from the VALUE_ECA&D dataset, considering the period 1991-2000 (type `help(VALUE_Igueldo_tp)` and `help(VALUE_Igueldo_tas)`).


```r
# precipitation
data(VALUE_Igueldo_tp)
obs <- VALUE_Igueldo_tp

# temperature
data(VALUE_Igueldo_tas)
obs.t <- VALUE_Igueldo_tas

```

####Predictors


**NCEP reanalysis** model data will be used as predictos and test data (type `help(NCEP_Iberia_tp)` and `help(NCEP_Iberia_tas)`).

```r
# precipitation
data(NCEP_Iberia_tp)
pred <- NCEP_Iberia_tp

# temperature
data(NCEP_Iberia_tas)
pred.t <- NCEP_Iberia_tas

```


Next the NCEP grid (pred) and the Igueldo station (obs) is plotted with `plotMeanField`.

```r
plotMeanField(pred)
points(obs$xyCoords[,1], obs$xyCoords[,2],  cex = 2, pch = 17)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods1.png)

###Bias correction methods

The bias correction methods implemented can be classified into scaling- and distributional-based methods. The former ones consist of using an additive or multiplicative scaling factors (e.g. delta and scaling) to correct the model simulations. The latter methods are the so-called quantile mapping techniques that adjust empirically (eQM) or parametrically (gQM and gpQM) some features of the probability distribution function. 

Among the available options for the different methods, a frequency adaptation is implemented for precipitation to alleviate the problem that arise when the dry day frequency in the raw model output is larger than in the observations, which would lead to a strong positive bias after the correction ([Wilcke et al. 2013](http://link.springer.com/article/10.1007%2Fs10584-013-0845-x)). In MeteoLab the frequency adaptation can be activated for eQM, gQM and gpQM. More often the model overestimates the light precipitation frequency (drizzling-effect), which is caught by the quantile mapping automatically. 

The available properties to define the methods are:

-method: "delta", "scaling", "eqm", "gqm" and "gpqm. See the examples below for further details in each method.

-pr.threshold: The minimum value that is considered as a non-zero precipitation. Ignored for varcode values different from "pr".

-multi.member: Should members be adjusted sepparately (TRUE, default), or jointly (FALSE)?. Ignored if the dataset has no members.

-window: Numeric value specifying the time window width used to calibrate. The window is centered on the target day. Default to NULL, which considers the whole period available.

-scaling.type: Character indicating the type of the scaling method. Options are "additive" or "multiplicative". This argument is ignored if "scaling" is not selected as the bias correction method.

-extrapolation: Character indicating the extrapolation method to be applied to correct test values that are out of the range of train values. Extrapolation is applied only to the "eqm" method. Options are "no" (Default: do not extrapolate) and "constant".

-theta (only for method 'gpqm'): upper threshold (and lower for the left tail of the distributions, if needed) above which values are fitted to a Generalized Pareto Distribution (GPD). Values below this threshold are fitted to a gamma (normal) distribution. By default, 'theta' is the 95th percentile (5th percentile for the left tail). 


#### Delta

This method consists on adding to the observations the mean change signal (delta method). It is applicable to any kind of variable but it is preferable to avoid it for bounded variables
(e.g. precipitation, wind speed, etc.) because values out of the variable range could be obtained (e.g. negative wind speeds...).

```r
cal <- biasCorrection (obs = obs, pred = pred, sim = pred, method = "delta")
```


```r
cal.t <- biasCorrection (obs = obs.t, pred = pred.t, sim = pred.t, method = "delta")
```


Once we have calibrated the simulation for the test period, we can validate the result against the observational reference. This can be easily done with function `quickDiagnostics` that returns two graphs. The first shows time-series of the original simulation (red), the calibrated simulation (blue) and the observation (black). The second graph is the quantile-quantile plot, that better illustrates the effect of the applied method.



```r
# grid cell corresponding to the SAN SEBASTIAN - IGUELDO station

x <- cal$xyCoords$x[findInterval(x = obs$xyCoords[1], vec = cal$xyCoords$x)]
y <- cal$xyCoords$y[findInterval(x = obs$xyCoords[2], vec = cal$xyCoords$y)]

loc <- c(x,y)
```

```r
# precipitation
quickDiagnostics(obs = obs, sim = pred, downscaled = cal, location = loc)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods2.png)


```r
# temperature
quickDiagnostics(obs = obs.t, sim = pred.t, downscaled = cal.t, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods3.png)


#### Scaling

This method is very similar to the delta method but, in this case, the correction consist on scaling the simulation with the difference (`scaling.type = "additive"`) or quotient (`scaling.type = "multiplicative"`) between the mean of the observations and the simulation in the train period. The *additive* version is preferably applicable to unbounded variables (e.g. temperature) and the *multiplicative* to variables with a lower bound (e.g. precipitation, because it also preserves the frequency). 

See [Wetterhall et al.2012](http://www.nonlin-processes-geophys.net/19/623/2012/npg-19-623-2012.html) for a comparison with more sophisticated methods considering the scaling method as a benchmark. 

```r
#For precipitation
cal <- biasCorrection (obs = obs, pred = pred, sim = pred, method = "scaling", 
scaling.type = "multiplicative")
#For temperature
cal.t <- biasCorrection (obs = obs.t, pred = pred.t, sim = pred.t, method = "scaling",
scaling.type = "additive")

```

```r
# precipitation
quickDiagnostics(obs = obs, sim = pred, downscaled = cal, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods4.png)


```r
# temperature
quickDiagnostics(obs = obs.t, sim = pred.t, downscaled = cal.t, location = loc)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods5.png)


#### eQM

The empirical quantile mapping is a very extended bias correction method which consists on calibrating the simulated Cumulative Distribution Function (CDF) by adding to the observed quantiles both the mean delta change and the individual delta changes in the corresponding quantile.


```r

cal <- biasCorrection (obs = obs, pred = pred, sim = pred, method = "eqm")
cal.t <- biasCorrection (obs = obs.t, pred = pred.t, sim = pred.t, method = "eqm")
```

```r
# precipitation
quickDiagnostics(obs = obs, sim = pred, downscaled = cal, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods6.png)

```r
# temperature
quickDiagnostics(obs = obs.t, sim = pred.t, downscaled = cal.t, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods7.png)




#### gQM

This parametric quantile mapping is based on the initial assumption that both observed and simulated intensity distributions are well approximated by the gamma distribution, therefore it uses the theorical instead of the empirical distribution. It is described in  [Piani et al. 2010](http://link.springer.com/article/10.1007%2Fs00704-009-0134-9). It is only applicable to precipitation. 

```r

cal <- biasCorrection (obs = obs, pred = pred, sim = pred, method = "gqm")

```

```r
# precipitation
quickDiagnostics(obs = obs, sim = pred, downscaled = cal, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods8.png)



#### gpQM

This method was proposed by  [Gutjahr and Heinemann 2013](http://link.springer.com/article/10.1007/s00704-013-0834-z). It is also a parametric quantile mapping based on a gamma and Generalized Pareto Distribution (GPD). By default, the threshold above which the GPD is fitted is the 95th percentile of the observed and the predicted wet-day distribution, respectively. The user can specify a different threshold by modifying the parameter theta, by giving the observational (predicted) threshold in the first (second) row and Nnodes columns. 


```r

cal <- biasCorrection (obs = obs, pred = pred, sim = pred, method = "gpqm", theta = .70)
```

```r
# precipitation
quickDiagnostics(obs = obs, sim = pred, downscaled = cal, location = loc)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods9.png)


***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)




```r
print(sessionInfo())
```





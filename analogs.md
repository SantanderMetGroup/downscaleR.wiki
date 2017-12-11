### Introduction of the problem
This is an example of how to downscale via the analogs method. The example will be done on the NCEP/NCAR Reanalysis 1 dataset, for the Igueldo station (San Sebastian - Spain) of the VALUE station dataset.

First we call the libraries.
```r
library(loadeR)
library(transformeR)
library(downscaleR)
```
### Predictands
With the purpose of running simple examples and illustrating the functionalities of downscaleR, several R-data objects are available in the package. This data is originally loaded with the `transformeR` package (an R package for climate data access and manipulation) that can be installed also from its (for more information go to the [wiki of transformeR](https://github.com/SantanderMetGroup/transformeR/wiki)).
In this example we will downscale precipitation and daily mean temperature for the Igueldo station, which has station ID = "000234". The data record for this stations ranges from 1982-12-01 to 2002-02-28 GMT.

```r
# precipitation
yp.igueldo <- subsetGrid(VALUE_Iberia_pr,station.id = "000234")
# temperature
yt.igueldo <- subsetGrid(VALUE_Iberia_tas,station.id = "000234")
```
### Predictors
The transformeR package has a pre-loaded version of the NCEP reanalysis of the Iberian peninsula for illustrating purposes. This version contains the humidity and temperature at 850hPa, and the sea level pressure (SLP) at the same time period as the VALUE_Iberia data. The predictors used for downscaling both temperature and precipitation are the same.

```r
x <- makeMultiGrid(NCEP_Iberia_hus850, NCEP_Iberia_ta850, NCEP_Iberia_psl)
```

The climatology of the NCEP humidity at 850hPa with the Igueldo location are plotted in the next figure
```r
spatialPlot(climatology(subsetDimension(x,dimension = "var",indices = 1)),backdrop.theme = "coastline")
points(yp.igueldo$xyCoords[,1], yp.igueldo$xyCoords[,2],  cex = 2, pch = 17)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods1.png)

Once we have loaded the NCEP variables, we split the data into a train and test set performing a 1 year leave-one-out cross-validation.
```r
indt <- (getShape(x,dimension = "time")-365):getShape(x,dimension = "time")
indT <- setdiff(1:getShape(x,dimension = "time"),indt)
xT <- subsetDimension(x,dimension = "time",indices = indT)
xt <- subsetDimension(x,dimension = "time",indices = indt)
yT.p <- subsetDimension(yp.igueldo,dimension = "time",indices = indT)
yt.p <- subsetDimension(yp.igueldo,dimension = "time",indices = indt)
yT.t <- subsetDimension(yt.igueldo,dimension = "time",indices = indT)
yt.t <- subsetDimension(yt.igueldo,dimension = "time",indices = indt)
```


We can project the data into an orthogonal basis which represents the directions of maximum variance, namely the empirical orthogonal functions (EOFs). The new coordinates in this basis are called principal components (PCs). By this procedure, we eliminate redundancy by orthogonalization and we filter noise by compressing data into sub-dimensional space. This is a typical approach in the atmospheric sciences due to the redundancy and irrelevancy nature of the synoptic variables.
```r
# precipitation
gridT.p <- prepare_predictors(xT,yT.p,PCA = list(v.exp = 0.95, which.combine = getVarNames(x)))
gridt.p <- prepare_newdata(xt,gridT.p)
# temperature
gridT.t <- prepare_predictors(xT,yT.t,PCA = list(v.exp = 0.95, which.combine = getVarNames(x)))
gridt.t <- prepare_newdata(xt,gridT.t)
```
NOTE: wether we would have compressed the data via PCs or not, we should have called the prepare_predictors and prepare_newdata functions anyway. This is because the downscaling function, downscale.train, handle data with an object structure outputted from these functions (type help("downscale.train") for more information). In particular to the analogs method in case no PCs are computed, a previous scaling of the NCEP variables via the localScaling (type help("localScaling")) function would have been necessarily performed in order to operate in the same range, and the calculated distances of the analogs would be then in the same scale.

### Analogs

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
cal <- biasCorrection(y = y, x = x, newdata = x, precipitation = TRUE, method = "delta")
```


```r
cal.t <- biasCorrection (y = y.t, x = x.t, newdata = x.t, method = "delta")
```


Once we have calibrated the simulation for the test period, we can validate the result against the observational reference. This can be easily done with function `quickDiagnostics` that returns two graphs. The first shows time-series of the original simulation (red), the calibrated simulation (blue) and the observation (black). The second graph is the quantile-quantile plot, that better illustrates the effect of the applied method.



```r
# precipitation
quickDiagnostics(y, x, cal, type = "daily", loc = y$xyCoords[1,])
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods2.png)


```r
# temperature
quickDiagnostics(y.t, x.t, cal.t, type = "daily", loc = y$xyCoords[1,])
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods3.png)


#### Scaling

This method is very similar to the delta method but, in this case, the correction consist on scaling the simulation with the difference (`scaling.type = "additive"`) or quotient (`scaling.type = "multiplicative"`) between the mean of the observations and the simulation in the train period. The *additive* version is preferably applicable to unbounded variables (e.g. temperature) and the *multiplicative* to variables with a lower bound (e.g. precipitation, because it also preserves the frequency). 

See [Wetterhall et al.2012](http://www.nonlin-processes-geophys.net/19/623/2012/npg-19-623-2012.html) for a comparison with more sophisticated methods considering the scaling method as a benchmark. 

```r
#For precipitation
cal <- biasCorrection (y = y, x = x, newdata = x, precipitation = TRUE, method = "scaling", 
                       scaling.type = "multiplicative")
#For temperature
cal.t <- biasCorrection (y = y.t, x = x.t, newdata = x.t, method = "scaling",
                         scaling.type = "additive")

```

```r
# precipitation
quickDiagnostics(y, x, cal, type = "daily", loc = y$xyCoords[1,])
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods4.png)


```r
# temperature
quickDiagnostics(y.t, x.t, cal.t, type = "daily", loc = y$xyCoords[1,])
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods5.png)


#### eQM

The empirical quantile mapping is a very extended bias correction method which consists on calibrating the simulated Cumulative Distribution Function (CDF) by adding to the observed quantiles both the mean delta change and the individual delta changes in the corresponding quantile.


```r

cal <- biasCorrection (y = y, x = x, newdata = x, precipitation = TRUE, method = "eqm")
cal.t <- biasCorrection (y = y.t, x = x.t, newdata = x.t, method = "eqm")
```

```r
# precipitation
quickDiagnostics(y, x, cal, type = "daily", loc = y$xyCoords[1,])
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods6.png)

```r
# temperature
quickDiagnostics(y.t, x.t, cal.t, type = "daily", loc = y$xyCoords[1,])
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods7.png)




#### gQM

This parametric quantile mapping is based on the initial assumption that both observed and simulated intensity distributions are well approximated by the gamma distribution, therefore it uses the theorical instead of the empirical distribution. It is described in  [Piani et al. 2010](http://link.springer.com/article/10.1007%2Fs00704-009-0134-9). It is only applicable to precipitation. 

```r

cal <- biasCorrection(y = y, x = x, newdata = x, precipitation = TRUE, method = "gqm")

```

```r
# precipitation
quickDiagnostics(y, x, cal, type = "daily", loc = y$xyCoords[1,])
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods8.png)



#### gpQM

This method was proposed by  [Gutjahr and Heinemann 2013](http://link.springer.com/article/10.1007/s00704-013-0834-z). It is also a parametric quantile mapping based on a gamma and Generalized Pareto Distribution (GPD). By default, the threshold above which the GPD is fitted is the 95th percentile of the observed and the predicted wet-day distribution, respectively. The user can specify a different threshold by modifying the parameter theta, by giving the observational (predicted) threshold in the first (second) row and Nnodes columns. 


```r

cal <- biasCorrection (y = y, x = x, newdata = x, precipitation = TRUE, method = "gpqm", theta = .70)
```

```r
# precipitation
quickDiagnostics(y, x, cal, type = "daily", loc = y$xyCoords[1,])
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/simpleApplicationOfTheMethods9.png)


***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)




```r
print(sessionInfo())
```
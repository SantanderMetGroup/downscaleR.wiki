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
To downscale we use the functions of the package downscaleR: downscale.train and downscale.predict. Among the available methods we have the analogs. The optional parameters for the analogs method are:
-n.analogs: An integer. Number of analogs. Default is 4.

-sel.fun: A string. Select a function to apply to the analogs selected for a given observation. Options are "mean", 
"wmean" (i.e., weighted mean), "max", "min", "median", "prcXX" (i.e., prc85 means the 85th percentile of the analogs values distribution). Default is "mean".

-window: An integer. Window of days removed when selecting analogs. If window = 7, then 7 days after the observation date and the 7 days before the observation date are removed. Default is 0.

-n.random: An integer. Choose N random analogs among the closest n.analogs. Default is NULL.

-pool: An integer. Number of auxiliary analogs in case there are NaN or NA in the original analogs.

```r
# Precipitation
model.p <- downscale.train(gridT.p,singlesite = TRUE, method = "analogs", n.analogs = 1, prediction =  TRUE)
pred.p  <- downscale.predict(gridt.p, model.p)
# Temperature
model.t <- downscale.train(gridT.t,singlesite = TRUE, method = "analogs",n.analogs = 1, prediction =  TRUE)
pred.t  <- downscale.predict(gridt.t, model.t)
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
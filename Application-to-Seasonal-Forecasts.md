
The goal of this practice is to apply and analyze the bias correction techniques shown in the previous demonstration ([3.1. Simple application of the methods](https://github.com/SantanderMetGroup/downscaleR/wiki/Simple-application-of-the-methods)) to calibrate the direct output of the seasonal forecasting. 


### Data

We will bias correct the seasonal forecasting data from the System4 model of 15 members using as reference the E-OBS gridded observation data. The corresponding available R objects in downscaleR are `EOBS_Iberia_tas` and `S4_Iberia_tas` for the train period 1991-2000 (observed period) and `S4_Iberia_tas_fut` for the test period 2001-2010 (non-observed period). All of them contain daily mean temperature for the winter season (type `help(EOBS_Iberia_tas)`, `help(S4_Iberia_tas)` and `help(S4_Iberia_tas_fut)` for more information).

Given that downscaleR is part of a bundle of R packages developed by the [SantanderMetGroup](http://meteo.unican.es/en/main), the R data objects available with this package have been previously loaded with packages from the same bundle, these are [`loadeR`](https://github.com/SantanderMetGroup/loadeR) and [`loader.ECOMS`](https://github.com/SantanderMetGroup/loadeR.ECOMS), the last is an extension of `loadeR` for seasonal forecasting data access and manipulation. 


```{r}
# observation
data(EOBS_Iberia_tas)
y <- EOBS_Iberia_tas

# predictor
data(S4_Iberia_tas)
x <- S4_Iberia_tas

# predictor in the test period
data(S4_Iberia_tas_fut)
newdata <- S4_Iberia_tas_fut
```

```r
plotClimatology(climatology(y, clim.fun = list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/ApplicationToSeasonalForecasts1.1.png)

Function `plotMeanGrid` let us to draw all the members of system4 data in the same figure. 

```r
plotClimatology(climatology(x, clim.fun = list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T))
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/ApplicationToSeasonalForecasts2.1.png)

### Bias correction applied to a observed period

Next the "eqm" method of bias correction is applied using the function `biasCorrection` in downscaleR. In this particular example we illustrate an in-sample calibration approach (i.e., the bias correction parameters are estimated with all available data). Other approaches to account for the sampling error in these estimates may incorporate out-of-sample calibration. Note that out-of-sample strategies will be less prone to generate artificial skill due to overfitting. The definition of different periods for calibration and simulation can be specified through the arguments 'x' and 'newdata' respectively, that in this example (in-sample calibration) correspond to the same object. The consideration of the joint distribution of all members (important to preserve the multimember spread) is indicated through the argument `multi.member = TRUE`.

```{r}
cal <- biasCorrection(y = y,
                      x = x,
                      newdata = x,
                      method = "eqm")

```
Once we have calibrated the simulation for the test period, we can validate the result against the observational reference. This can be easily done for a selected location with function `quickDiagnostics`, that returns two graphs. The first shows time-series of the original simulation (red), the calibrated simulation (blue) and the observation (black). The second graph is the quantile-quantile plot, that better illustrates the effect of the applied method.

```{r}
loc <- c(-5, 42)
quickDiagnostics(y, x, cal, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/ApplicationToSeasonalForecasts3.png)


We can also plot the different grids and compare the spatial pattern.

```{r}
par(mfrow = c(1,3))
plotMeanGrid(y)
plotMeanGrid(x)
plotMeanGrid(cal)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/ApplicationToSeasonalForecasts4.png)


### Bias correction applied to a non-observed period

Next the "eqm" and "scaling" methods of bias correction are applied, using different periods for calibration and simulation.


```{r}
# In the case of the temperature these are two of the bias correction methods available:
cal1 <- biasCorrection(y = y,
                      x = x,
                      newdata = newdata, 
                      method = "scaling",
                      scaling.type = "multiplicative")
cal2 <- biasCorrection(y = y,
                      x = x,
                      newdata = newdata,
                      method = "eqm")
# This is a plot that performs the mean of all stations
library(visualizeR)
tercilePlot(x, obs = y, color.pal = "ypb")# Raw skill
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/ApplicationToSeasonalForecasts5.png)

In order to show the spread of the spatial mean of the ensemble of bias correction methodologies we could draw the plume of the corrected seasonal forecast with the function `polygon` of the graphics package, including the multi-method mean  (scaling and eqm) for the corrected forecast (black line) and the direct output (red line). Next, an example for the last member considered (5) is shown.

```{r}
newdataMean <- aggregateGrid(newdata, 
                                aggr.mem = list(FUN = mean, na.rm = TRUE), 
                                aggr.lat = list(FUN = mean, na.rm = TRUE), 
                                aggr.lon = list(FUN = mean, na.rm = TRUE))
cal1Mean <- aggregateGrid(cal1, 
                            aggr.mem = list(FUN = mean, na.rm = TRUE), 
                            aggr.lat = list(FUN = mean, na.rm = TRUE), 
                            aggr.lon = list(FUN = mean, na.rm = TRUE))
cal2Mean <- aggregateGrid(cal2, 
                            aggr.mem = list(FUN = mean, na.rm = TRUE), 
                            aggr.lat = list(FUN = mean, na.rm = TRUE), 
                            aggr.lon = list(FUN = mean, na.rm = TRUE))

newdataMeanData <- newdataMean$Data

spatialMean <- matrix(data = NA, ncol = 2, nrow = length(newdataMeanData))
spatialMean[,1] <- cal1Mean$Data
spatialMean[,2] <- cal2Mean$Data

ens.mean <- rowMeans(spatialMean)
dates <- as.POSIXlt(x$Dates$start, tz="GMT")
dates.test <- as.POSIXlt(newdata$Dates$start, tz="GMT")

par(mfrow = c(1,1))
plot(dates.test, ens.mean, ylim = range(spatialMean), ty = 'l', 
     ylab = "Spatial Mean", xlab = "time")
polygon(x = c(dates.test, rev(dates.test)), 
        y = c(apply(spatialMean, MARGIN = 1, FUN = min, na.rm = TRUE), 
              rev(apply(spatialMean, MARGIN = 1, FUN = max, na.rm = TRUE))), 
        border = "transparent", col = rgb(0,0,1,.3))
lines(dates.test, newdataMeanData, col = "red")

```
![](http://meteo.unican.es/work/downscaler/wiki/figs/ApplicationToSeasonalForecasts6.png)

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)

```{r}
print(sessionInfo())

```

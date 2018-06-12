The goal of this practice is to apply and analyze the bias correction techniques shown in the previous demonstration to calibrate the direct output of the seasonal forecasting. 


## Data

We will bias correct the seasonal forecasting data from 9 models of CFS using as reference the E-OBS gridded observation data. The train period considered is 1983-2001 (observed period) and the test period is 2002 (non-observed period). Here we use the mean temperature for the winter season.


```r
# observation
data(EOBS_Iberia_tas)
y <- subsetGrid(EOBS_Iberia_tas, years = 1983:2001)

# predictor
data(CFS_Iberia_tas)
x <- subsetGrid(CFS_Iberia_tas, years = 1983:2001)

# predictor in the test period
newdata <- subsetGrid(CFS_Iberia_tas, years = 2002)
```

```r
library(visualizeR)
spatialPlot(climatology(y, clim.fun = list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-32-1.png)

Function `spatialPlot` let us to draw all the members of CFS data in the same figure. 

```r
spatialPlot(climatology(x, clim.fun = list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-33-1.png)


## Bias correction applied to a observed period

Next the "eqm" method of bias correction is applied using the function `biasCorrection` in downscaleR. In this particular example we illustrate an in-sample calibration approach (i.e., the bias correction parameters are estimated with all available data). Other approaches to account for the sampling error in these estimates may incorporate out-of-sample calibration. Note that out-of-sample strategies will be less prone to generate artificial skill due to overfitting. The definition of different periods for calibration and simulation can be specified through the arguments 'x' and 'newdata' respectively, that in this example (in-sample calibration) correspond to the same object. The consideration of the joint distribution of all members (important to preserve the multimember spread) is indicated through the argument `multi.member = TRUE`.

```r
cal <- biasCorrection(y = y,
                      x = x,
                      newdata = x,
                      method = "eqm")

```
Once we have calibrated the simulation for the test period, we can validate the result against the observational reference. This can be easily done for a selected location with function `quickDiagnostics`, that returns two graphs. The first shows time-series of the original simulation (red), the calibrated simulation (blue) and the observation (black). The second graph is the quantile-quantile plot, that better illustrates the effect of the applied method.

```r
loc <- c(-5, 42)
quickDiagnostics(y, x, cal, location = loc)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-35-1.png)


We can also plot the different grids.

```r
spatialPlot(climatology(cal))
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-36-1.png)


## Bias correction applied to a non-observed period

This is a tercile plot (type `?tercilePlot`) that performs the mean of all stations and shows the skill of the seasonal forecasting models:

```r
tercilePlot(CFS_Iberia_tas, obs = EOBS_Iberia_tas, year.target = 2002, color.pal = "ypb")
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-37-1.png)

Next the "eqm" and "scaling" methods of bias correction are applied, to bias correct out-of-sample data (`newdata`, year 2002).

```r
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
```

In order to show the spread of the spatial mean of the ensemble and the effect of the correction we can use function `temporalPlot`. 

Next we plot the data used for calibration and also the out-of-sample series (corrected and non-corrected):

```r
temporalPlot(y, x, newdata, cal1, cols = c("black", "red", "red", "blue"))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-40-01.png)

To see the effect of the correction in detail, next we only plot year 2002 for the first method of bias correction:

```r
temporalPlot(newdata, cal1, cols = c("red", "blue"))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-41-01.png)

Finally, next we generate a similar plot to compare both bias correction methods. Here we can see that the "eqm" method results in less multi-member variability:

```r
temporalPlot(cal1, cal2, cols = c("blue", "green"))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-42-01.png)

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)

```{r}
print(sessionInfo())

```

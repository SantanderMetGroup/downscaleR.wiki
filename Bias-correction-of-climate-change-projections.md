In the next example CORDEX climate change projections (period 2081-2100 and rcp8.5) are corrected using as observational reference VALUE station data (type `?VALUE_Iberia_pr`, `?CORDEX_Iberia_pr` and `CORDEX_Iberia_pr.rcp85`. 

```r
# precipitation
data(VALUE_Iberia_pr)
y <- VALUE_Iberia_pr
data("CORDEX_Iberia_pr")
x <- CORDEX_Iberia_pr
data("CORDEX_Iberia_pr.rcp85")
newdata <- CORDEX_Iberia_pr.rcp85
cal <- biasCorrection(y = y, x = x,
                          newdata = newdata,
                          precipitation = TRUE,
                          method = "eqm",
                          extrapolation = "constant",
                          window = c(30, 15),
                          wet.threshold = 0.1)
```
Plot the resulting time series for Igueldo station with function `temporalPlot`:

```r
# time series plotting for Igueldo station
VALUE.obs <- subsetGrid(y, station.id = "000234") # observation
CDX.cal <- subsetGrid(cal, station.id = "000234") # CORDEX RCP8.5 corrected
CDX.hist <- interpGrid(x, getGrid(VALUE.obs)) # CORDEX historical
CDX.raw <- interpGrid(newdata, getGrid(VALUE.obs)) # CORDEX RCP8.5
temporalPlot(VALUE.obs, CDX.hist, CDX.cal, CDX.raw, 
             cols = c("black", "red", "green", "red"))
```

Red series are the non-corrected CORDEX data (historical and rcp8.5), the black line is the observation and the green one is the corrected CORDEX rcp8.5 data.

![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-30-01.png)
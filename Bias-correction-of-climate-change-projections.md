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


```r
# time series plotting for Igueldo station
VALUE.obs <- subsetGrid(y, station.id = "000234")
CDX.cal <- subsetGrid(cal, station.id = "000234")
CDX.hist <- interpGrid(x, getGrid(VALUE.obs))
CDX.raw <- interpGrid(newdata, getGrid(VALUE.obs))
temporalPlot(VALUE.obs, CDX.hist, CDX.cal, CDX.raw, 
             cols = c("black", "red", "green", "red"))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/bias_correction_figs/unnamed-chunk-30-01.png)
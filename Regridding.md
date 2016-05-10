
### Regridding/interpolation

Function `interpGrid` performs the interpolation of gridded datasets into a new user-defined grid using bilinear weights or nearest-neighbour methods. In the following, we illustrate the different options that are supported using gridded data from the NCEP/NCAR Reanalysis 1 dataset. Note the the same operation can be done on multimember grids. Optionally, parallelization is supported for bilinear interpolation.

In general, the preferred choice for interpolation is nearest-neighbours, being the default method. If a bilinear interpolation approach is chosen, there are two different algorithm implementations, that can be selected using the argument `bilin.method`:
* The `"akima"` choice (the default when bilinear method is in use) uses `akima::interp`. Faster, but does not support missing data in the input grid.
* The `"fields"` option uses the `fields::interp.surface.grid` algorithm implementation. Much slower than `akima`, but able to handle missing data. 




Grid data:
```r
data(NCEP_Iberia_tas)

plotMeanGrid(NCEP_Iberia_tas)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation7.png)

<!--
Station data:
```r
data(VALUE_Iberia_tas)

x <- getCoordinates(VALUE_Iberia_tas)$x
y <- getCoordinates(VALUE_Iberia_tas)$y
plot(x,y, pch = 10, col = "blue")
# Load coastline lines for reference
load(url("http://meteo.unican.es/work/downscaler/aux/wlines.rda"), verbose = TRUE)
lines(wlines)

```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation8.png)
-->


```r
# Bilinear interpolation to a smaller domain centered in Spain using a 0.5 degree resolution
# in both X and Y axes
GtoG <- interpGrid(NCEP_Iberia_tas, 
                           new.coordinates = list(x = c(-10,5,.5), y = c(36,44,.5)),
                           method = "bilinear")

## [2016-02-18 10:47:31] Performing bilinear interpolation... may take a while
## [2016-02-18 10:47:31] Done

plotMeanGrid(GtoG)

```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation9.png)

Note that new attributes "interpolation", "resX" and "resY" indicate that the original data have been interpolated:

```r
attributes(GtoG$xyCoords)

## $names
## [1] "x" "y"
## 
## $projection
## [1] "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs +towgs84=0,0,0"
## 
## $resX
## [1] 0.5
## 
## $resY
## [1] 0.5
## 
## $interpolation
## [1] "bilinear"
```

We could use `method = "nearest"` to perform the nearest neighbour interpolation in all the cases of this worked example, for instance:

```r
GtoG <- interpGrid(NCEP_Iberia_tas, 
                           new.coordinates = list(x = c(-10,5,.5), y = c(36,44,.5)),
                           method = "nearest")

## [2016-02-18 10:47:32] Performing nearest interpolation... may take a while
## [2016-02-18 10:47:44] Done

plotMeanGrid(GtoG)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation10.png)

The `new.coordinates`argument can be filled with an existing grid of other loaded data. We can use function `getGrid`to extract the coordinates:

```r
data(tp_forecast)
par(mfrow = c(1,3))
plotMeanGrid(tp_forecast)
plotMeanGrid(NCEP_Iberia_tas)

# Bilinear interpolation to a smaller domain centered in Spain using a 0.5 degree resolution
# in both X and Y axes
new.coordinates <- getGrid(tp_forecast)
GtoG.new <- interpGrid(NCEP_Iberia_tas, new.coordinates = new.coordinates,
                            method = "bilinear")

## [2016-02-18 10:47:45] Performing bilinear interpolation... may take a while
## [2016-02-18 10:47:45] Done
```

The warning messages indicate that the bounding box of the `new.coordinates` definition is outside the boundaries of the input grid bounding box.

```r
plotMeanGrid(GtoG.new)
par(mfrow = c(1,1))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation11.png)


<!---
#### From grid to points

```r
new.coordinates <- list(x = VALUE_Iberia_tas$xyCoords[,1], y = VALUE_Iberia_tas$xyCoords[,2])
attr(new.coordinates,"type") <- "location"

GtoP <- interpGrid(NCEP_Iberia_tas, new.coordinates = new.coordinates, method = "bilinear")

## [2016-02-18 10:47:46] Performing bilinear interpolation... may take a while
## [2016-02-18 10:47:47] Done

x <- getCoordinates(GtoP)$x
y <- getCoordinates(GtoP)$y
plot(x, y,  pch = 10, col = "blue")

library(fields)
world(add=TRUE)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation12.png)


#### From points to grid

```r
new.coordinates <- list(x = NCEP_Iberia_tas$xyCoords$x, y = NCEP_Iberia_tas$xyCoords$y)
# or...
new.coordinates <- getGrid(NCEP_Iberia_tas)

PtoG <- interpGrid(VALUE_Iberia_tas, new.coordinates = new.coordinates, method = "bilinear")

plotMeanGrid(PtoG)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation13.png)

-->

<!--

### Time aggregation

Function `timeAggregation` in `downscaleR` performs data transformation to the desired time scale ("daily", "monthly" or "annual") by specifying an aggregation function. In this example, daily precipitation data is loaded and the annual accumulated precipitation (sum of the daily precipitation) is obtained:

```r
data(NCEP_Iberia_tp)
```
* Obtaining the annual accumulated precipitation:

```r
tp_annual <- timeAggregation(NCEP_Iberia_tp, aggr.d = "sum", aggr.m = "sum", aggr.y = "sum")

## Data is not sub-daily: aggr.d will be ignored
## Applying sum monthly aggregation function
## [2016-02-18 10:47:48] Aggregating...
## [2016-02-18 10:47:48] Done.
## Applying sum annual aggregation function
## [2016-02-18 10:47:48] Aggregating...
## [2016-02-18 10:47:48] Done.
```

The message returned by the function reports that the input data is not sub-dalily, thus we could omit the `aggr.d` argument:

```r
tp_annual <- timeAggregation(NCEP_Iberia_tp, aggr.m = "sum", aggr.y = "sum")

## Applying sum monthly aggregation function
## [2016-02-18 10:47:48] Aggregating...
## [2016-02-18 10:47:48] Done.
## Applying sum annual aggregation function
## [2016-02-18 10:47:48] Aggregating...
## [2016-02-18 10:47:48] Done.
```

Note that the aggregation is done by steps, this is, data is first monthly aggregated and then annually. However, `timeAggregation` allows the direct aggregation of daily data into annual data:

```r
tp_annual <- timeAggregation(NCEP_Iberia_tp, aggr.y = "sum")

## Applying sum annual aggregation function
## [2016-02-18 10:47:49] Aggregating...
## [2016-02-18 10:47:49] Done.
```

To obtain monthly data, argument `aggr.y` is omitted:
```r
tp_monthly <- timeAggregation(NCEP_Iberia_tp, aggr.m = "sum")

## Applying sum monthly aggregation function
## [2016-02-18 10:47:49] Aggregating...
## [2016-02-18 10:47:49] Done.
```

Monthly data can be also the input:
```r
tp_annual <- timeAggregation(tp_monthly, aggr.y = "sum")

## Applying sum annual aggregation function
## [2016-02-18 10:47:49] Aggregating...
## [2016-02-18 10:47:49] Done.
```

```r
# Plots of the daily and annual precipitation
par(mfrow = c(1,2))
plotMeanGrid(NCEP_Iberia_tp)
plotMeanGrid(tp_annual)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation14.png)

-->
***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)

```r
print(sessionInfo())

## R version 3.2.3 (2015-12-10)
## Platform: x86_64-pc-linux-gnu (64-bit)
## Running under: Ubuntu 14.04.3 LTS
## 
## locale:
##  [1] LC_CTYPE=en_US.UTF-8          LC_NUMERIC=C                 
##  [3] LC_TIME=es_ES.UTF-8           LC_COLLATE=en_US.UTF-8       
##  [5] LC_MONETARY=es_ES.UTF-8       LC_MESSAGES=en_US.UTF-8      
##  [7] LC_PAPER=es_ES.UTF-8          LC_NAME=es_ES.UTF-8          
##  [9] LC_ADDRESS=es_ES.UTF-8        LC_TELEPHONE=es_ES.UTF-8     
## [11] LC_MEASUREMENT=es_ES.UTF-8    LC_IDENTIFICATION=es_ES.UTF-8
## 
## attached base packages:
## [1] grid      stats     graphics  grDevices utils     datasets  methods  
## [8] base     
## 
## other attached packages:
## [1] fields_8.3-6      maps_3.0.2        spam_1.3-0        loadeR_0.2-0     
## [5] loadeR.java_1.1-0 rJava_0.9-8      
## 
## loaded via a namespace (and not attached):
##  [1] lattice_0.20-31 digest_0.6.8    bitops_1.0-6    formatR_1.2    
##  [5] magrittr_1.5    evaluate_0.7    stringi_0.4-1   sp_1.1-0       
##  [9] akima_0.5-12    rmarkdown_0.6.1 tools_3.2.3     stringr_1.0.0  
## [13] RCurl_1.95-4.7  yaml_2.1.13     abind_1.4-3     htmltools_0.2.6
## [17] knitr_1.10.5

```


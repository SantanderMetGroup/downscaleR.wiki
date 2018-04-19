## 1. Introduction: Predictors and predictand
As we mentioned in the [data transformation section](https://github.com/SantanderMetGroup/downscaleR/wiki/Standard-data-manipulation), [transformeR](https://github.com/SantanderMetGroup/transformeR/wiki) is an auxiliar package implementing a number of transformation and post-processing functionalities. Moreover, it provides a number of simple datasets (observations, reanalysis, climate change projections and seasonal forecasts, all restricted to a domain covering the Iberian peninsula) which will be used in this wiki to illustrate the functionalities of `downscaleR`.
```r
library(transformeR)
data(package = "transformeR")
```
In order to illustrate the training and cross-validation of (perfect prog) downscaling methods we will use the `NCEP_Iberia` reanalysis data (including three common large scale predictors `psl`, `tas850`, `hus850`) as predictors, and the [VALUE](http://www.value-cost.eu) observations data for precipitation (`pr`) and mean temperature (`tas`) as predictands. Note that this dataset contains information for 11 stations in the Iberian peninsula; in some cases we will consider a single station (Igueldo - San Sebastian, Spain; ID = "000234") to graphically illustrate the results. The temporal coverage of these datasets is 1982-2002 (only winter data, DJF). 

These datasets were loaded with the `loadeR` package and preserve the data structure used in the `climate4R` framework, containing information about the variable (`Variable`), dates (`Dates`), coordinates (`xyCoordS`) and the data (`Data`). 
```r
library(downscaleR)
# Selecting predictand (y) and predictor (x)
data("VALUE_Iberia_pr","VALUE_Iberia_tas")
y <- VALUE_Iberia_tas 
data("NCEP_Iberia_hus850", "NCEP_Iberia_psl", "NCEP_Iberia_ta850")
x <- makeMultiGrid(NCEP_Iberia_hus850, NCEP_Iberia_psl, NCEP_Iberia_ta850)
xx <- localScaling(x, scale = TRUE, spatial.frame = "field") # standardizing the predictors
```
In the case of station data, there is an additional element with station metadata (`Metadata`, including the station names and IDs: `y$Metadata`). The climatology of the predictand and predictors can be easily visualized with the `spatialPlot` function (from the `visualizeR` package).

```r
library(visualizeR)
spatialPlot(climatology(y), backdrop.theme = "countries", colorkey=T)
spatialPlot(climatology(xx), backdrop.theme = "countries")
```


library(downscaleR)
data("NCEP_Iberia_hus850", "NCEP_Iberia_psl", "NCEP_Iberia_ta850")

str(y$Metadata)
```



## 2. Model Training 
The transformeR package has a pre-loaded version of the NCEP reanalysis of the Iberian peninsula for illustrating purposes. This version contains the humidity and temperature at 850hPa, and the sea level pressure (SLP) at the same time period as the VALUE_Iberia data. The predictors used for downscaling both temperature and precipitation are the same.

```r
data("NCEP_Iberia_hus850", "NCEP_Iberia_ta850", "NCEP_Iberia_psl")
x <- makeMultiGrid(NCEP_Iberia_hus850, NCEP_Iberia_ta850, NCEP_Iberia_psl)
```

The climatology of the NCEP humidity at 850hPa with the Igueldo location are plotted in the next figure
```r
spatialPlot(climatology(subsetDimension(x,dimension = "var",indices = 1)),backdrop.theme = "coastline")
points(yp.igueldo$xyCoords[,1], yp.igueldo$xyCoords[,2],  cex = 2, pch = 17)
```

Once we have loaded the NCEP variables, we split the data into a train and test set performing a 1 year leave-one-out cross-validation.
```r
xT <- subsetGrid(x, years = 1983:1998)
xt <- subsetGrid(x, years = 1999:2000)
yT.p <- subsetGrid(yp.igueldo,years = 1983:1998)
yt.p <- subsetGrid(yp.igueldo,years = 1999:2000)
yT.t <- subsetGrid(yt.igueldo,years = 1983:1998)
yt.t <- subsetGrid(yt.igueldo,years = 1999:2000)
```
Typical approaches in the climate sciences are to compress the predictors via some dimensionality reduction technique or to feed the model with raw data but with a previous standardizing of the variables. In this example we will face the problem by using raw data whereas in the genealized linear model we will apply principal component analysis, in order to illustrate both examples: standardize raw data and principal components analysis.

```r
xt <- localScaling(xt,base = xT,scale = TRUE)
xT <- localScaling(xT,scale = TRUE)
# precipitation
gridT.p <- prepare_predictors(xT,yT.p)
gridt.p <- prepare_newdata(xt,gridT.p)
# temperature
gridT.t <- prepare_predictors(xT,yT.t)
gridt.t <- prepare_newdata(xt,gridT.t)
```
NOTE: the test set has been scaled with the mean and standard deviation of the train set.

### Analogs
To downscale we use the functions of the package downscaleR: downscale.train and downscale.predict. Among the available methods we have the analogs. The optional parameters for the analogs method are:
-n.analogs: An integer. Number of analogs. Default is 4.

-sel.fun: A string. Select a function to apply to the analogs selected for a given observation. Options are "mean", 
"wmean" (i.e., weighted mean), "max", "min", "median", "prcXX" (i.e., prc85 means the 85th percentile of the analogs values distribution). Default is "mean".

-window: An integer. Window of days removed when selecting analogs. If window = 7, then 7 days after the observation date and the 7 days before the observation date are removed. Default is 0.

-n.random: An integer. Choose N random analogs among the closest n.analogs. Default is NULL.

-pool: An integer. Number of auxiliary analogs in case there are NaN or NA in the original analogs.

```r
# precipitation
model.p <- downscale.train(gridT.p,singlesite = TRUE, method = "analogs", n.analogs = 1, prediction =  TRUE)
pred.p  <- downscale.predict(gridt.p, model.p)
# temperature
model.t <- downscale.train(gridT.t,singlesite = TRUE, method = "analogs",n.analogs = 1, prediction =  TRUE)
pred.t  <- downscale.predict(gridt.t, model.t)
```

To evaluate the goodness of a model we can build a linear model among the predictions and the observations for the test period. The following code compares the prediction and the observation for the chosen station, Igueldo. The parameter r2 serves us as a metric of the goodness of the model.

```r
# precipitation
df <- cbind.data.frame("predicted" = pred.p$Data,
                       "observed" = yt.p$Data)
plot(df$observed, df$predicted, ylab = "Predicho", xlab = "observado")
grid()
modelo.reg <- lm(predicted ~ observed, data = df)
abline(reg = modelo.reg, col = "red")
title(pred.t$Metadata$name)
mtext(paste("r2 =", round(summary(modelo.reg)$adj.r.squared, 2)))

# temperature
df <- cbind.data.frame("predicted" = pred.t$Data,
                       "observed" = yt.t$Data)
plot(df$observed, df$predicted, ylab = "Predicho", xlab = "observado")
grid()
modelo.reg <- lm(predicted ~ observed, data = df)
abline(reg = modelo.reg, col = "red")
title(pred.t$Metadata$name)
mtext(paste("r2 =", round(summary(modelo.reg)$adj.r.squared, 2)))
```

## 3. Model cross-validation
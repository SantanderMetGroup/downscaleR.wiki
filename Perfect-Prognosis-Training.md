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
We could also use the functionalities of `transformeR` to select, e.g. a single station (Igueldo) for a particular period (e.g. year 2000) and plot the results.  

```r
igueldo.2000 <- subsetGrid(y,station.id = "000234",years = 2000)
temporalPlot(igueldo.2000)
```

## 2. Model Training 

`downscaleR` allows to prepare the specific predictors to be used to train the statistical downscaling model using the function `prepare_predictors`, which allows to define local (from the nearest gridboxes for each station) and/o spatial (PCs from single or combined variables) predictors. Different options are illustrated below:

```r
xy.simple <- prepare_predictors(x = x, y = y)
xy.local <- prepare_predictors(x = x, y = y, 
               local.predictors = list(n.neighs = 4, neigh.vars = getVarNames(x)))
xy.pc <- prepare_predictors(x = x, y = y,
               PCA = list(v.exp = 0.95, which.combine = getVarNames(x)))
xy.full <- prepare_predictors(x = x, y = y, 
               PCA = list(v.exp = 0.95, which.combine = getVarNames(x)),
               local.predictors = list(n.neighs = 4, neigh.vars = getVarNames(x)))
```
The function `downscale.train` trains a specific downscaling method using the prepared data. It returns both the predicted values (`pred`) and the model (`conf`), which can be used to obtained downscaled values for new data using the `downscale.predict` function. 

```r
analog <- downscale.train(xy.simple, method = "analogs", n.analogs = 1)
```
Note that the `analog$pred` preserves the same data structure of the predictand and, therefore, it can be transformed and visualized using the same functions. For instance, we can easily visualize the observations and predictions for the Igueldo station for a particular year (for the sake of visualization simplicity) as follows:
```r
igueldo.2000 <- subsetGrid(y,station.id = "000234",years = 2000)
pred.2000 <- subsetGrid(analog$pred,station.id = "000234",years = 2000)
temporalPlot(igueldo.2000, pred.2000)
```
We could, for instance, split the data in two subsets and separate the last year to test the results.
```r
xT <- subsetGrid(x, years = 1983:1999)
xt <- subsetGrid(x, years = 2000)
yT <- subsetGrid(y,years = 1983:1999)
yt <- subsetGrid(y,years = 2000)
xy.simple <- prepare_predictors(xT,yT)
analog <- downscale.train(xy.simple, method = "analogs", n.analogs = 1)
new <- prepare_newdata(xt,xy.simple)
pred  <- downscale.predict(new, analog)
```

## 3. Model cross-validation

```r
analog.PCA.nn.cv <- downscale.cv(x = x, y = y, scale = TRUE, method = "analogs", n.analogs = 1, folds = 5,
                                 PCA = list(v.exp = 0.95, which.combine = getVarNames(x)),
                                 local.predictors = list(n.neighs = 4, neigh.vars = getVarNames(x)))$Data
```

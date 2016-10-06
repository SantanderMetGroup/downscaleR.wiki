

### Loading Data
####Observation data


The VALUE_ECA&D dataset contains weather data of 86 stations spread over Europe, and is available for download:

```r

download.file("http://meteo.unican.es/work/downscaler/data/VALUE_ECA_86_v2.tar.gz", 
              destfile = "mydirectory/VALUE_ECA_86_v2.tar.gz")
# Extract files from the tar.gz file
untar("mydirectory/VALUE_ECA_86_v2.tar.gz", exdir = "mydirectory")
# Data inventory
value <- "mydirectory/VALUE_ECA_86_v2"

stationInfo(value)
```



In particular, we see that the SAN SEBASTIAN-IGUELDO station is the number 41 in the dataset (code = "000234"). 

There are different options for loading arbitrary stations from a dataset (see section [3.2. Accessing and loading station data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/OaccessingLoadingStationData.html)). In this case we are interested in loading just one single station, located in San Sebastian and called "Igueldo". The easiest approach is to provide an (approximated) coordinate to San Sebastian (-2.03N, 43.30N), and the function will return the closest station to the given point. Alternatively, it is also possible to retrieve the station from its code (safer in case there are other stations in the proximity that may be confounded):

```r
obs <- loadStationData(dataset = value, 
                                 var = "tmean", 
                                 stationID = "000234", 
                                 season=c(12,1,2), 
                                 years = 1991:2000)
```

There is an R-object equivalent to the loading example shown (type `help(VALUE\_Igueldo\_tas)`), thus, the previous steps can be skiped:

```r
data(VALUE_Igueldo_tas)
obs <- VALUE_Igueldo_tas
```


####Model data


In this example, the NCEP reanalysis data will be used, that can be accessed and loaded remotely through the **ECOMS User Data Gateway (ECOMS-UDG)** with `loadECOMS` function from package [ecomsUDG.Racess](https://meteo.unican.es/trac/wiki/udg/ecoms/RPackage) or, as in this case, accessing the *netcdf* files remotely with downscaleR through the corresponding *ncml* file (see section [1.1. Accessing and loading grid data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/MDaccessingGridData.html)). However, in this case, we are going to use a subdomain of the NCEP dataset encompassing the period 1961-2010 for the Iberian Peninsula, which is available in a tar.gz file for download:


```r
download.file("http://meteo.unican.es/work/downscaler/data/Iberia_NCEP.tar.gz", 
              destfile = "mydirectory/Iberia_NCEP.tar.gz")
# Extract files
untar("mydirectory/Iberia_NCEP.tar.gz", exdir = "mydirectory")
# Define the path to the ncml file
ncep <- "mydirectory/Iberia_NCEP.ncml"
```

```r
dir <- "/home/maialen/WORK/LOCAL/downscaler_wiki/"
ncep <- (paste(dir, "data/datasets/Iberia_NCEP/Iberia_NCEP.ncml", sep=""))
```

The set of predictors (*a.k.a.* atmospheric pattern) P5 is next loaded for the training period. A single variable for a specific spatiotemporal domain is what we term a *field* in `downscaleR` terminology. In this case, for the same spatio-temporal domain we are loading two different variables, that can be merged together forming a *multifield*. A multifield can be loaded from a given dataset using the `loadMultiField` function, that takes care of regridding to ensure the spatial matching of the different input fields. (NOTE: it is also possible to load the different fields sepparately and then join them using the multifield constructor `makeMultiField`.

Next, We load the variables of the atmospheric pattern P5 (mean surface temperature and sea-level pressure) whose standard names are "tas" and "psl" respectively, as indicated in the vocabulary (see `help("vocabulary")` for details). 


```r
modeldata <- loadMultiField(ncep, vars = c("tas","psl"), 
                       lonLim = c(-10,5), 
                       latLim = c(34,44), 
                       season = c(12,1,2), 
                       years = 1991:2010)
# This is how the multifield looks like:
plotMeanField(modeldata)
```

##### Subsetting the model data in train and test data

In this example, we are using NCEP both for train and test, considering different time periods for each. Next we apply function `subsetField` to the multifield to extract the data corresponding to the train and test periods (1991-2000 and 2001-2010 respectively):

```r

train <- subsetField(field = modeldata, years = 1991:2000)
test <- subsetField(field = modeldata, years = 2001:2010)
```


###Principal Components and EOFs

It is a standard practice in atmospheric science to apply principal component analysis (PCA, *a.k.a.* EOF analysis) to the predictors, eliminating the large amount of redundant information while minimizing the loss of variability, being therefore an efficient technique for reduction of data dimensionality. Thus, instead of using the raw multifield loaded as predictor (which is also possible), we will perform a previous PCA on it. In this example, we will retain the PCs explaining the 99% of the variability of each field (although note that it is also possible to retain all PCs, or a user-defined number of them: type `help("prinComp")` for details).

```r
pca.pred <- prinComp(train, v.exp = .99)

```

The main spatial modes after the PCA can be visually inspected using the `plotEOF` function. For instance, for sea-level pressure these are all the EOFs obtained:

```r
plotEOF(pca.pred, "psl")
```

### Application of the analog method

The analog method is applied to the NCEP test data. The arguments follow the order observations > predictors > test data. Further additional arguments control the different options of the analog construction, but the default values are ok for this example (type `help("analogs")` for more details):

```r
output <- analogs(obs, pca.pred, test)

```

***
NOTE: Instead on the principal components results, the argument pred can be filled with the original multifield. The use of the function would be similar:

```r
# Do not run, just as an example
noPCA.output <- analogs(obs, train, test)

```

However, note that due to the advantages of using EOFs rather than the raw fields, in the following only the results from using the principal components will be shown.

***

The structure of the output is similar to that of the input observations, but the attributes in the Data element indicate that this is the output of an analog downscaling, and that the test data correspond to NCEP (note that the value of the last attribute depends on the user machine, as dataset is locally stored):

```r
attributes(output$Data)

```

####Validation of results

In order to show a brief comparison of the downscaled series versus the actual series, we load the validation data from the VALUE dataset for the test period:

```r

val <- loadStationData(dataset = value, 
                       var = "tmean", 
                       stationID = "000234", 
                       season = c(12,1,2), 
                       years = 2001:2010)

```

The following lines make a basic comparison of the observed and downscaled time series for the validation period, generating the next figure:


```r
# The test period is coerced to a POSIXlt class object to define the temporal dimension
test.period <- as.POSIXlt(val$Dates$start, tz = "GMT")

# Plot1
plot(test.period, output$Data, ty = 'l', ylab = "tasmin")
lines(test.period, val$Data, col = "blue", lty = 2)
legend("topleft", c("Observed", "Downscaled"), lty = c(1,2), col = c(1,4))
# Plot2
plot(val$Data, output$Data, asp = 1, ylab = "Observed", xlab = "Downscaled", col = "blue")
lm1 <- lm(val$Data ~ output$Data)
abline(reg = lm1, col = "red")
r2 <- round(summary(lm1)$adj.r.squared, 2)
bias <- round(mean(output$Data - val$Data, na.rm = TRUE), 2)
mtext(paste("Rsq =", r2, " / bias = ", bias))
```

The result obtained can be checked against the results in [Gutiérrez et al 2013](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-11-00687.1), by comparing the correlation obtained in this exercise (r^2 = 0.44, equivalent to a correlation of ~0.66), as obtained depicted in Fig. 6 (Upper left panel on the right block, corresponding to method M1a.). From these results we can expect a notable improvement of model performance.


Altough we have downscaled daily data, we can analyze the inter-annual variability, using `getYearsAsINDEX` function to extract the year as index to calculate the desired statistics. In the next example the annual mean and sd is computed and plotted.

```r
#Annual time series plot
##Year index of the test period
years <- getYearsAsINDEX(val)

##Compute statistic
x <- tapply(val$Data, INDEX = years, FUN = mean)
xs <- tapply(val$Data, INDEX = years, FUN = sd)
y <- tapply(test$Data[1,,3,3], INDEX = years, FUN = mean)
ys <- tapply(test$Data[1,,3,3], INDEX = years, FUN = sd)
w <- tapply(output$Data, INDEX = years, FUN = mean, na.rm = T)
ws <- tapply(output$Data, INDEX = years, FUN = sd, na.rm = T)

plot(1:10, x, lwd = 2, ty = "l", ylim = c(-5,15), xlab = "Years",
ylab = "Annual mean of the Daily tp", cex = .6)
polygon(x = c(1:10, 10:1), y =c (xs+x,rev(x-xs)), col ="grey", border = NA)
polygon(x = c(1:10, 10:1), y =c (ys+y,rev(y-ys)), col = rgb(1,0,0,0.2), border = NA)
polygon(x =  c(1:10, 10:1), y =c (ws+w,rev(w-ws)), col = rgb(0,0,1,0.2), border = NA)
lines(1:10, x, lwd = 2, ty = "l")
lines(1:10, y, lwd = 2, ty = "l", col = "red")
lines(1:10, w, col = "blue", lwd = 2)
legend(6,10, legend = c("observed", "simulated", "downscaled"),
fill = c("black", "red", "blue"), box.lwd = 0, cex = .6)

```

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)


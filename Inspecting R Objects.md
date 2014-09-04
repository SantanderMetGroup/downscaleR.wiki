# Inspecting R Objects

## Aim of the practice

Learn the basics of operating with R objects created by commonly used R packages, such as _sp_. 

## Requirements

* This practice assumes you have a working installation of the ecomsUDG.Raccess package ([see intallation instructions](https://meteo.unican.es/trac/wiki/EcomsUdg/RPackage))
* We will also use the _sp_ package, available in the CRAN repositories. It can be installed within an R console with administrative permissions with: `install.packages('sp')`

## Practice Steps

### Loading example data

In this practice, we will use an example forecast of daily mean surface temperature for July 2006 considering the first member of the CFSv2 hindcast. This data can be adquired inside a R session by requesting it to the ECOMS-UDG portal:

```
require(ecomsUDG.Raccess)
loginECOMS_UDG('myusername', 'mypassword')
ref <- loadECOMS(dataset = "CFSv2_seasonal_16", var = "tas", members = 1, lonLim = c(-10,-1), latLim = c(36,40), season = 7, years = 2006, leadMonth = 0, time = "DD")
```

When the command has finished downloading all the data, we can plot the mean field, which we will convert afterwards to an spatial object.

```
# This is the spatial mean of the reference field
ref.field <- apply(ref$Data, MARGIN = c(3,2), FUN = mean, na.rm = TRUE)
plotMeanField(ref)
```

Now we can convert the mean field to an _sp_ object using the grid coordinates:

```
require(sp)
xy <- expand.grid(ref$xyCoords$x, ref$xyCoords$y)
# This step ensures regularity of the CFS grid, which is not perfectly regular:
xy.coords <- coordinates(points2grid(points = SpatialPoints(xy), tolerance = .003))	
df <- cbind(data.frame(xy.coords), as.vector(t(ref.field)))
names(df) <- c("x","y","ref.field")
coordinates(df) <- c(1,2)
gridded(df) <- TRUE
``` 


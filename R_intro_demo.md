# DEMO: Introduction to R objects


In this demo we will load a R object containing climate data. In particular, the objects 
we are using are the output of some loading functions of the R package `downscaleR`, that we are using during 
the next days in the SPECS Workshop.


## 1. Loading a package 

First of all, it is necessary to invoke the library `downscaleR`, whose data we are using. As previously indicated, many packages contain example data that is useful in order to illustrate examples or to show the user the characteristics or functionalities of the package they are using. After loading the package `downscaleR` that we have already installed, we will load one of such examples datasets:
      
```R
library(downscaleR)
```
```rout
## Loading required package: rJava
## Loading required package: downscaleR.java
## NetCDF Java Library v4.3.22 (27 May 2014) loaded and ready
## Loading required package: maps
## downscaleR version 0.4-1 (06-Sep-2014) is loaded
```

Note that a number of messages appear when loading the library. Many packages include such startup messages, displaying different information deemed relevant for the user, or just as a confirmation that the library has been successfully loaded. It also indicates other packages that the loaded package needs to work: these are called "dependencies".

## 2. Loading an example dataset

Next, the command `data` is invoked in order to load an example dataset. In this case, this is a type of object returned by `downscaleR` that we call a _field_. However, we shall enter in details during the next sessions this week, and now we will just concentrate on data structures and how to handle them.

```R
data(iberia_ncep_psl)
```

Remember that the command `str` is our best friend (excepting some particular situations) for exploring an object:

```R      
str(iberia_ncep_psl)      
```
```rout
## List of 4
##  $ Variable:List of 3
##   ..$ varName   : chr "psl"
##   ..$ isStandard: logi TRUE
##  ..$ level     : NULL
##  $ Data    : num [1:1805, 1:6, 1:10] 101095 100928 100760 100958 101388 ...
##   ..- attr(*, "dimensions")= chr [1:3] "time" "lat" "lon"
##  $ xyCoords:List of 2
##   ..$ x: num [1:10] -12.5 -10 -7.5 -5 -2.5 0 2.5 5 7.5 10
##   ..$ y: num [1:6] 35 37.5 40 42.5 45 47.5
##   ..- attr(*, "projection")= chr "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs +towgs84=0,0,0"
##  $ Dates   :List of 2
##   ..$ start: chr [1:1805] "1990-12-01 00:00:00 GMT" "1990-12-02 00:00:00 GMT" "1990-12-03 00:00:00 GMT" "1990-12-04 00:00:00 GMT" ...
##   ..$ end  : chr [1:1805] "1990-12-02 00:00:00 GMT" "1990-12-03 00:00:00 GMT" "1990-12-04 00:00:00 GMT" "1990-12-05 00:00:00 GMT" ...
##  - attr(*, "dataset")= chr "NCEP"
##  - attr(*, "source")= chr "ECOMS User Data Gateway"
##  - attr(*, "URL")= chr "<http://meteo.unican.es/ecoms-udg>"
```

The output of `str` says that the object loaded is a list of 4 elements. 

```R
class(iberia_ncep_psl)
```
```rout
## [1] "list"
```
```R
length(iberia_ncep_psl
```
```rout
## [1] 4
```

As we already know, a list is a special R data structure, in the sense that it is the only one able to contain data of different classes. Next we will expore its different components.

## 3. Dissecting the structure of an object

The first element of the list is names `Variable`. It contains information of the name of the variable (as a character), a logical indicating if the variable is standard (logical) and the vertical level of the variable. In this case, the element `level` is empty (it is assigned a `NULL`):

```R
> iberia_ncep_psl$Variable
```
```rout
## $varName
## [1] "psl"

## $isStandard
## [1] TRUE

## $level
## NULL
```
      
We get an identical output as above using the `[[` symbol, as in `iberia_ncep_psl[["Variable"]]` and `iberia_ncep_psl[[1]]` 

The next element is named `Data`, but we will focus on this at the end. Next, there is an element called `xyCoords`, which is in turn another list:

```R
str(iberia_ncep_psl$xyCoords)
```
```rout
## List of 2
##  $ x: num [1:10] -12.5 -10 -7.5 -5 -2.5 0 2.5 5 7.5 10
##  $ y: num [1:6] 35 37.5 40 42.5 45 47.5
##  - attr(*, "projection")= chr "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs +towgs84=0,0,0"
```

The element `xyCoords` contains the georeference information of the data loaded. It is composed of a named list of length 2, with components `x` and `y`, and it also has an attribute, that can be extracted as follows:

```R
attributes(iberia_ncep_psl$xyCoords)
```
```rout
## $names
## [1] "x" "y"

## $projection
## [1] "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs +towgs84=0,0,0"
## # Note that the names of the list are another attribute
```
This is how we acces an attribute in particular using its name:

```R
attributes(iberia_ncep_psl$xyCoords)$projection
```
```
## [1] "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs +towgs84=0,0,0"
```

The attribute is a character string. We won't enter now in details explaining its meaning. It is enough by now to know that it contains georeference information regarding the projection of the data.

Let's have a quick look to the spatial domain of the object:

```R
coordinate.grid <- expand.grid(iberia_ncep_psl$xyCoords$x, iberia_ncep_psl$xyCoords$y)
plot(coordinate.grid, asp = 1, col = "blue", xlab = "lon", ylab = "lat")
world(add = TRUE)
```

![](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/xyCoords.png)

We have also the time information, which is another list:

In order to unequivocally define the time resolution of a variable, there are two vectors of dates instead of one, called `start` and `end` respectively. As their name indicate, the represent give the lower (inclusive) and upper (exclusive) bounds of the time interval for which each data verifies.

```R
str(iberia_ncep_psl$Dates)
```
```rout
## List of 2
##  $ start: chr [1:1805] "1990-12-01 00:00:00 GMT" "1990-12-02 00:00:00 GMT" "1990-12-03 00:00:00 GMT" "1990-12-04 00:00:00 GMT" ...
##  $ end  : chr [1:1805] "1990-12-02 00:00:00 GMT" "1990-12-03 00:00:00 GMT" "1990-12-04 00:00:00 GMT" "1990-12-05 00:00:00 GMT" ...
```      
Note that the dates are stored as a character string. It is straightforward in this case to convert them to the `POSIXlt` time class in R in order to extract time information and perform operations on the data:

```R
start <- as.POSIXlt(iberia_ncep_psl$Dates$start, tz = "GMT")
end <- as.POSIXlt(iberia_ncep_psl$Dates$end, tz = "GMT")      
```

```R
end[1]-start[1] # Difference between start and end (daily data in this case)
```
```rout
## Time difference of 1 days
```
```R
range(start) # This gives the period encompassed by the dataset (20 years)
```
```rout
## [1] "1990-12-01 GMT" "2010-02-28 GMT"
```
```R
unique(start$year + 1900)
```
```rout
## [1] 1990 1991 1992 1993 1994 1995 1996 1997 1998 1999 2000 2001 2002 2003 2004 2005 2006 2007 2008 2009 2010
```

```R
season <- unique(start$mon + 1) # This is the season (DJF, winter)
season
```
```rout
## [1] 12  1  2
```

```R
month.name[season]
```
```rout
## [1] "December" "January"  "February"
```
## 

## 4. Handling data arrays

Until now we have seen that the object loaded contains variable information, geo-referencing information and time information, but.. Where are the data?

The data are stored in the element `Data` of the object:





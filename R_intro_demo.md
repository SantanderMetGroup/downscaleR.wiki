# DEMO: Introduction to R objects


In this demo we will load a R object containing climate data. In particular, the objects 
we are using are the output of some loading functions of the R package `downscaleR`, that we are using during 
the next days in the SPECS Workshop.


## Loading a package and an example dataset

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

Note that a number of messages appear when loading the library. Many packages include such startup messages, displaying different information deemed relevant for the user, or just as a confirmation that the library has been successfully loaded. It also indicates other packages that the loaded package needs to work: these are called ``dependencies''.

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

As we already know, a list is a special R data structure, in the sense that it is the only one able to contain data of different modes (logical, numeric, character ...). Next we will expore its different components:







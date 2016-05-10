
### Creating a multigrid from existing grids

An object formed by two or more variables sharing a common spatial grid and time span is termed a **multigrid**. The constructor `makeMultiGrid` allows creating a multigrid from a collection of grids. The spatial and temporal consistency of the different grids must be checked by the user, which can resort to the `interpGrid` and `getGrid` methods to this aim. Otherwise, the function will stop raising an error.

```r
data(NCEP_Iberia_tas)
data(NCEP_Iberia_tp)
example.mg <- makeMultiGrid(NCEP_Iberia_tas, NCEP_Iberia_tp)
```

Note the behaviour of `plotMeanGrid` when a multigrid is given as input:

```r
plotMeanGrid(example.mg)
```

![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation1.png)

The data structure of a multigrid incorporates a new dimension in the `Data` array, labelled `var`, along which the different variables composing the multigrid are stacked:

```r
str(example.mg$Data)
 
## num [1:2, 1:903, 1:7, 1:9] 16.1 1 18.6 1 19.5 ...
## - attr(*, "dimensions")= chr [1:4] "var" "time" "lat" "lon"
```

The opposite operation (i.e. extracting a variable from a multigrid), can be done with function `subsetGrid`.

```r
tas <- subsetGrid(example.mg, var = "tas")

```
Go to section [Spatio-temporal subsetting](https://github.com/SantanderMetGroup/downscaleR/wiki/Spatio-temporal subsetting) for more examples of data subsetting.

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
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] loadeR_0.0-1      loadeR.java_1.0-0 rJava_0.9-8      
## 
## loaded via a namespace (and not attached):
##  [1] digest_0.6.8    bitops_1.0-6    grid_3.2.3      formatR_1.2    
##  [5] magrittr_1.5    spam_1.3-0      evaluate_0.7    stringi_0.4-1  
##  [9] rmarkdown_0.6.1 tools_3.2.3     stringr_1.0.0   RCurl_1.95-4.7 
## [13] maps_3.0.2      fields_8.3-6    yaml_2.1.13     abind_1.4-3    
## [17] htmltools_0.2.6 knitr_1.10.5
```

### EOF analysis

It is common practice the application of data dimensionality techniques like principal component (EOF, empirical orthogonal functions) analysis. The use of EOFs ([see the example](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_demo#34-principal-components-and-eofs)) provides a number of advantages against the use of the raw predictors alone (Benestad, 2001; Gutiérrez et al., 2013), since it prevents from problems related to the multicollinearity of the spatial fields and also allows to filter-out high frequency variability which may not be properly linked to the local scale. Moreover, the typical spatial scale considered for the predictor fields vary according to the particular timescale. Large scale quasi hemispheric-like patterns are considered for monthly-seasonal timescales, whereas smaller domains (a few thousands of kilometres) are typically considered for daily applications (see, e.g. the analysis in Gutiérrez et al., 2004). Moreover, in the former case, ocean-derived variables (mainly SST) and climate oscillation indices (e.g. ENSO, NAO, AO, etc.) are additionally considered as predictors in some applications (see, e.g. Johansson et al., 1998). In **downscaleR**, the PCA/EOF analysis is undertaken by the `prinComp` function and related methods (`gridFromPCs`, `plotEOF`...).


There is a wide variety of methods and techniques used in the context of perfect prog downscaling. A popular method widely used for its relative simplicity if the analogs approach. This is the only available method so far in **downscaleR**, but many more currently under development will be available in future releases.




It is a standard practice in atmospheric science to apply principal component analysis (PCA, *a.k.a.* EOF analysis) to the predictors, eliminating the large amount of redundant information while minimizing the loss of variability, being therefore an efficient technique for reduction of data dimensionality. 

# Loading Data

In this example, the NCEP reanalysis data will be used, that can be accessed and loaded remotely through the **ECOMS User Data Gateway (ECOMS-UDG)** with `loadECOMS` function from package [ecomsUDG.Racess](https://meteo.unican.es/trac/wiki/udg/ecoms/RPackage) or accessing the *netcdf* files remotely with downscaleR through the corresponding *ncml* file (see section [1.1. Accessing and loading grid data](http://meteo.unican.es/work/downscaler/wiki/Rmd_html/MDaccessingGridData.html)). However, in this case, we are going to use a subdomain of the NCEP dataset encompassing the period 1961-2010 for the Iberian Peninsula, which is available in a tar.gz file for download:


```r
download.file("http://meteo.unican.es/work/downscaler/data/Iberia_NCEP.tar.gz", 
              destfile = "data/datasets/Iberia_NCEP.tar.gz")
# Extract files from the tar.gz file
untar("mydirectory/Iberia_NCEP.tar.gz", exdir = "mydirectory")
# Define the path to the ncml file
ncep <- "mydirectory/Iberia_NCEP/Iberia_NCEP.ncml"
```



The set of predictors (*a.k.a.* atmospheric pattern) P5 is next loaded for the training period. A single variable for a specific spatiotemporal domain is what we term a field in `downscaleR` terminology. In this case, for the same spatio-temporal domain we are loading two different variables, that can be merged together forming a multigrid with `makeMultiGrid`.

We are interested in the variables of the atmospheric pattern P5 (mean surface temperature and sea-level pressure) whose standard names are "tas" and "psl" respectively, as indicated in the vocabulary (see `help("vocabulary")` for details). 

```r
pred <- loadMultiField(ncep, vars = c("tas","psl"), 
                       lonLim = c(-11,5), 
                       latLim = c(35,46), 
                       season = c(12,1,2), 
                       years = 1991:2000)
# This is how the multifield looks like:
plotMeanField(pred)
```

#Principal Components and EOFs

Here, a PCA is performed to the *multifield* previously loaded. In this example, we will retain the PCs explaining the 99% of the variability of each field (although note that it is also possible to retain all PCs, or a user-defined number of them: type `help("prinComp")` for details).

```r
pca.pred <- prinComp(pred, v.exp = .99)

```

The main spatial modes after the PCA can be visually inspected using the `plotEOF` function. For instance, for sea-level pressure these are all the EOFs obtained:

```r
plotEOF(pca.pred, "psl")
```


In this example, we will retain the PCs explaining the 90\% of the variability of each field (although note that it is also possible to retain all PCs, or a user-defined number of them: type \texttt{help("prinComp")} for details). The main spatial modes after the PCA can be visually inspected using the plotEOF function. For instance, for sea-level pressure these are all the EOFs obtained:

The main spatial modes after the PCA can be visually inspected using the \texttt{plotEOF} function. For instance, for sea-level pressure these are two of the EOFs obtained:

```r
plotEOF(pcaNCEP, "psl", n.eofs = 2)
```

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)


```r
print(sessionInfo())
```


### EOF analysis

It is common practice the application of data dimensionality techniques like principal component (EOF, empirical orthogonal functions) analysis. The use of EOFs ([see the example](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_demo#34-principal-components-and-eofs)) provides a number of advantages against the use of the raw predictors alone (Benestad, 2001; Gutiérrez et al., 2013), since it prevents from problems related to the multicollinearity of the spatial fields and also allows to filter-out high frequency variability which may not be properly linked to the local scale. Moreover, the typical spatial scale considered for the predictor fields vary according to the particular timescale. Large scale quasi hemispheric-like patterns are considered for monthly-seasonal timescales, whereas smaller domains (a few thousands of kilometres) are typically considered for daily applications (see, e.g. the analysis in Gutiérrez et al., 2004). Moreover, in the former case, ocean-derived variables (mainly SST) and climate oscillation indices (e.g. ENSO, NAO, AO, etc.) are additionally considered as predictors in some applications (see, e.g. Johansson et al., 1998). In **downscaleR**, the PCA/EOF analysis is undertaken by the `prinComp` function and related methods (`gridFromPCs`, `plotEOF`...).


There is a wide variety of methods and techniques used in the context of perfect prog downscaling. A popular method widely used for its relative simplicity if the analogs approach. This is the only available method so far in **downscaleR**, but many more currently under development will be available in future releases.




It is a standard practice in atmospheric science to apply principal component analysis (PCA, *a.k.a.* EOF analysis) to the predictors, eliminating the large amount of redundant information while minimizing the loss of variability, being therefore an efficient technique for reduction of data dimensionality. 

In this example, two different variables, are merged forming a multigrid with `makeMultiGrid`.

```r
data(NCEP_Iberia_tp)
data(NCEP_Iberia_tas)
pred <- makeMultiGrid(NCEP_Iberia_tas, NCEP_Iberia_tp)

# This is how the multifield looks like:
plotMeanField(pred)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation15.png)

#Principal Components and EOFs

Here, a PCA is performed to the *multifield* previously loaded. In this example, we will retain the PCs explaining the 90% of the variability of each field (although note that it is also possible to retain all PCs, or a user-defined number of them: type `help("prinComp")` for details).

```r
pca.pred <- prinComp(pred, v.exp = .90)

## [2016-03-03 15:32:45] Performing PC analysis on 2 variables plus their combination...
## [2016-03-03 15:32:45] Done
```

The main spatial modes after the PCA can be visually inspected using the `plotEOF` function. For instance, for sea-level pressure these are all the EOFs obtained:

```r
plotEOF(pca.pred, "tp")
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation16.png)

And these are only the first two EOFs:

```r
plotEOF(pca.pred, "tp", n.eofs = 2)
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation17.png)

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)


```r
print(sessionInfo())
```


This section describes two approaches used to post-process and calibrate the direct output of the numerical modeling: Bias correction techniques and Model Output Statistics. As a difference with the Perfect Prog approach, these two methodologies correct directly the target variable from the GCM (or RCM) output, e.g. precipitation, using the corresponding local observations at a desired number of stations (or at a regular grid of interpolated observations).

## Bias Correction:

Bias Correction (BC) techniques work with the predicted and observed PDFs/CDFs and, thus, do not preserve the original  temporal correspondence of the model output. These techniques have became popular in the last decade due to their simplicity and straightforward application; however, several limiting problems have been recently identified for these methods (White and Toumi, 2013; Maraun, 2013). In order to alleviate some of these problems, a number of extensions have been recently published. For instance, to avoid stationarity, BC techniques conditioned on weather types have been recently introduced, showing that they are more sensitive to possible shifts in the large-scale circulation during the projection period (Wetterhall et al., 2012).

In the [downscaleR R-package](https://github.com/SantanderMetGroup/downscaleR/), the user can find the standard bias correction techniques used in the literature (scaling factors and qq-map) as well as other recently published extensions of these techniques (e.g. the multi-variable bias-correction ISI-MIP method, Hempel et al. 2013). In the case of precipitation, an additional parametric qqmap method (Piani) is also available and a frequency adaptation is implemented in all versions of qqmap to alleviate the problem that arise when the dry day frequency in the raw model output is larger than in the observations (Wilcke et al. 2013). 

The bias correction methods implemented in downscaleR are included in the functions [biasCorrection](https://github.com/SantanderMetGroup/downscaleR/blob/master/R/biasCorrection.R) and [isimip](https://github.com/SantanderMetGroup/downscaleR/blob/master/R/isimip.R). These two functions work directly with the object obtained loading [Observations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data) and/or [Simulations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets) with the [loadeR](https://github.com/SantanderMetGroup/loadeR) or the [ECOMS-UDG R-access](https://github.com/SantanderMetGroup/loadeR.ECOMS) packages, which provide the data in the format required for the input arguments of the above functions:
* `y`: A grid or station data containing the observed climate data for the training period
* `x`: A grid containing the simulated climate by the model for the same variable `y` for the training period.
* `newdata`: A grid containing the simulated climate for the variables used in `x`, but considering the test/projection period.

Next the different methods

* **Delta**
This is the simplest bias correction method, which consists on adding the mean change signal to the observations (delta method). This method corresponds to case g=1 and f=0 in [Amengual et al. 2012](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-10-05024.1). This method is applicable to any kind of variable but it is preferable not to apply it to bounded variables (e.g. precipitation, wind speed, etc.) because values out of range could be obtained.

```R
# Applying the Delta Method
sim <- biasCorrection (obs, pred, sim, method = "delta")
```

* **Scaling**
This method is very similar to the delta method but, in this case, the correction consist on scaling the simulation with the difference (`scaling.type = "additive"`) or quotient (`scaling.type = "multiplicative"`) between the mean of the observations and the simulation in the train period. The *additive* version is preferably applicable to unbounded variables (e.g. temperature) and the *multiplicative* to variables with a lower bound (e.g. precipitation, because it also preserves the frequency). 

See [Wetterhall et al.2012](http://www.nonlin-processes-geophys.net/19/623/2012/npg-19-623-2012.html) for a comparison with more sophisticated methods considering the scaling method as a benchmark. 

```R
# Applying the Scaling method
sim1 <- biasCorrection (obs, pred, sim, method = "scaling", scaling.type = "additive", pr.threshold = 1)
sim2 <- biasCorrection (obs, pred, sim, method = "scaling", scaling.type = "multiplicative", pr.threshold = 1)

```
* **Empirical Quantile Mapping (eQM)**
This is the most popular bias correction method which consists on calibrating the simulated Cumulative Distribution Function (CDF) by adding to the observed quantiles both the mean delta change and the individual delta changes in the corresponding quantiles. This is equivalent to f=g=1 in [Amengual et al. 2012](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-10-05024.1). This method is applicable to any kind of variable.

```R
# Applying the quantile-quantile (eQM) method
# Temperature or other variable
sim <- biasCorrection (obs, pred, sim, method = "eqm") 
# In the case of precipitation we should include the threshold considered of wet/dry days
sim <- biasCorrection (obs, pred, sim, method = "eqm", pr.threshold = 1)
```

* **Parametric Quantile Mapping: gamma distribution (gQM)**
This method is based on the initial assumption that both observed and simulated intensity distributions are well approximated by the gamma distribution, therefore is a parametric q-q map that uses the theorical instead of the empirical distribution. It is described in  [Piani et al. 2010](http://link.springer.com/article/10.1007%2Fs00704-009-0134-9). It is only applicable to precipitation.

```R
# Applying the gQM method
sim <- biasCorrection (obs, prd, sim, method = "gqm", pr.threshold = 1)
```

* **Parametric Quantile Mapping: gamma and Generalized Pareto Distribution (gpQM)**
This method was proposed by [Gutjahr and Heinemann 2013](http://link.springer.com/article/10.1007/s00704-013-0834-z). It is also a parametric quantile mapping based on a gamma and Generalized Pareto Distribution (GPD). By default, the threshold above which the GPD is fitted is the 95th percentile of the observed and the predicted wet-day distribution, respectively. The user can specify a different threshold by modifying the parameter theta, by giving the observational (predicted) threshold in the first (second) row and Nnodes columns.

```R
# Applying the gpQM method
sim <- biasCorrection (obs, prd, sim, method = "gpqm", pr.threshold = 1)
```



* **The multi-variable ISI-MIP method**
Recently,  [Hempel et al.2013](http://www.earth-syst-dynam.net/4/219/2013/esd-4-219-2013.pdf) proposed a new bias correction methodology within the ISI-MIP Project, the first Inter-Sectoral Impact Model Intercomparison Project, funded by the German Federal Ministry of Education and Research (BMBF). This method has been developed to preserve the change signal (trend, climate change signal, etc.) and can be applied to several variables (precipitation, mean, maximum and minimum temperature, windspeed and eastward/northward components, radiation, pressure and humidity). The main difference with the rest of bias correction methods shown previously is that the ISI-MIP method includes dependencies between some variables. That is, to correct some of the variables (maximum/minimum temperatures and eastward/northward wind components) others are needed (mean temperature and windspeed). Then, this method can not be included in the biasCorrection function and we should use the isimip function.

```R
# Applying the ISI-MIP method
# Temperature or other variable:
sim <- isimip(obs, prd, sim)
# In the case of precipitation we should include the threshold considered of wet/dry days:
sim <- isimip(obs, prd, sim, pr.threshold = 1)
```

## References
1. R.A.I. Wilcke, T. Mendlik and A. Gobiet (2013) Multi-variable error correction of regional climate models. Climatic Change, 120, 871–887, doi:10.1007/s10584-013-0845-x
2. A. Amengual, V. Homar, R. Romero, S. Alonso, and C. Ramis (2012) A Statistical Adjustment of Regional Climate Model Outputs to Local Scales: Application to Platja de Palma, Spain. J. Climate, 25, 939–957. doi: http://dx.doi.org/10.1175/JCLI-D-10-05024.1 
3. C. Piani, J. O. Haerter and E. Coppola (2009) Statistical bias correction for daily precipitation in regional climate models over Europe, Theoretical and Applied Climatology, 99 (1-2), 187-192, doi: 10.1007/s00704-009-0134-9
4. S. Hempel, K. Frieler, L. Warszawski, J. Schewe, and F. Piontek (2013) A trend-preserving bias correction – the ISI-MIP approach. Earth Syst. Dynam., 4, 219–236, doi:10.5194/esd-4-219-2013
5. White, R. H. and Toumi, R. (2013) The limitations of bias correcting regional climate model inputs, Geophysical Research Letters, 40, 29072912, doi:10.1002/grl.50612, http://onlinelibrary.wiley.com/doi/10.1002/grl.50612/abstract.
6. Maraun, D. (2013) Bias Correction, Quantile Mapping, and Downscaling: Revisiting the Inflation Issue, Journal of Climate, 26, 2137–2143, doi:10.1175/JCLI-D-12-00821.1, http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-12-00821.1.
7. Wetterhall, F., Pappenberger, F., He, Y., Freer, J. and Cloke, H.L. (2012) Conditioning model output statistics of regional climate model precipitation on circulation patterns, Nonlin. Processes Geophys., 19, 623–633, doi:10.5194/npg-19-623-2012, http://www.nonlin-processes-geophys.net/19/623/2012/.
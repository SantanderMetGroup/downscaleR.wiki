This section describes two approaches used to post-processing the direct output of the numerical modeling: Bias correction techniques and Model Output Statistics. As a difference with the Perfect Prog approach, these two methodologies use the same variable from the GCM (or RCM) and the local observations (e.g. 2-meters air temperature or precipitation amount).

## Bias Correction:

Bias correction techniques —which directly work with the predicted and observed PDFs/CDFs and, thus, do not preserve the temporal correspondence between predictors and predictands— have became popular in the last decade due to their straightforward application. However, several limiting problems have been recently identified for these methods White and Toumi (2013); Maraun (2013). To avoid stationarity, bias correction techniques conditioned on weather types have been recently introduced, showing that they are more sensitive to possible shifts in the large-scale circulation (Wetterhall et al., 2012).

In the [downscaleR R-package](https://github.com/SantanderMetGroup/downscaleR/), the user can find the main bias correction techniques used in the literature (delta method, qq-map, etc...) and other recently published (ISI-MIP). For a more detailed description, the user is referred to the main publications describing these techniques which are included at the end of this page.

All the bias correction methods implemented in downscaleR are included in the functions [biasCorrection](https://github.com/SantanderMetGroup/downscaleR/blob/master/R/biasCorrection.R) and [isimip](https://github.com/SantanderMetGroup/downscaleR/blob/master/R/isimip.R). These two functions work directly with the object obtained loading [Observations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Station-Data) and/or [Simulations](https://github.com/SantanderMetGroup/downscaleR/wiki/Accessing-Gridded-Datasets) with the downscaleR or the [ECOMS-UDG R-access](https://github.com/SantanderMetGroup/ecomsUDG.Raccess) packages. In particular, these are the arguments of these functions:

* `obs`: A field or station data containing the observed climate data for the training period
* `pred`: A field containing the simulated climate by the model for the same variable as `obs` for the training period.
* `sim`: A field containing the simulated climate for the variables used in `pred`, but considering the test period.

The methods available are qq-map (quantile-quantile mapping), delta, unbiasing, scaling, Piani (only for precipitation) and ISI-MIP. Dealing with precipitation, a frequency adaptation is implemented to alleviate the problem that arise when the dry day frequency in the raw model output is larger than in the observations, which would lead to a strong positive bias after the correction when using q-q map ([Wilcke et al. 2013](http://link.springer.com/article/10.1007%2Fs10584-013-0845-x)). More often the model overestimates the light precipitation frequency (drizzling-effect), which is caught by the qq-map automatically.

* **Delta**
This is the simplest bias correction method, which consists on adding to the observations the mean change signal (delta method). According to  [Amengual et al. 2012](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-10-05024.1) this would be the case g=1 and f=0. This method is applicable to any kind of variable but it is preferable to not apply it to bounded variables (e.g. precipitation, wind speed, etc.) because values out of range could be obtained.

```R
# We estimate the unbiased simulation: Delta Method
sim <- biasCorrection (obs, pred, sim, method = "delta")
```

* **Unbiasing**
This method is very similar to the delta method but, in this case, the correction consist on adding to the simulation the mean diference between the observations and the simulation in the train period. This method is preferably applicable to unbounded variables (e.g. temperature).

```R
# We estimate the unbiased simulation: Unbiasing
sim <- biasCorrection (obs, pred, sim, method = "unbiasing")
```
* **Scaling**
This method consists on scaling the simulation by the quotient of the mean observed and simulated in the train period. This method is preferably applicable to variables with a lower bound, such as precipitation, because it preserves the frequency also. 

```R
# We estimate the unbiased simulation: Scaling
sim <- biasCorrection (obs, pred, sim, method = "scaling", pr.threshold = 1)
```
* **Quantile-Quantile Mapping (qqmap)**
This is a very extended bias correction method which consists on calibrating the simulated Cumulative Distribution Function (CDF) by adding to the observed quantiles both the mean delta change and the individual delta changes in the corresponding quantiles. This is equivalent to f=g=1 in [Amengual et al. 2012](http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-10-05024.1). This method is applicable to any kind of variable.

```R
# We estimate the unbiased simulation: QQ-Map
# Temperature or other variable
sim <- biasCorrection (obs, pred, sim, method = "qqmap") 
# In the case of precipitation we should include the threshold considered of wet/dry days
sim <- biasCorrection (obs, pred, sim, method = "qqmap", pr.threshold = 1)
```

* **Piani**
This method is based on the initial assumption that both observed and simulated intensity distributions are well approximated by the gamma distribution, therefore is a parametric q-q map that uses the theorical instead of the empirical distribution. It is described in  [Piani et al. 2010](http://link.springer.com/article/10.1007%2Fs00704-009-0134-9). It is only applicable to precipitation.

```R
# We estimate the unbiased simulation: Piani et al. 2010
sim <- biasCorrection (obs, prd, sim, method = "piani", pr.threshold = 1)
```

* **ISI-MIP**
Recently,  [Hempel et al.2013](http://www.earth-syst-dynam.net/4/219/2013/esd-4-219-2013.pdf) proposed a new bias correction methodology within the ISI-MIP Project, the first Inter-Sectoral Impact Model Intercomparison Project, funded by the German Federal Ministry of Education and Research (BMBF). This method has been developed to preserve the change signal (trend, climate change signal, etc.) and can be applied to several variables (precipitation, mean, maximum and minimum temperature, windspeed and eastward/northward components, radiation, pressure and humidity). The main difference with the rest of bias correction methods shown previously is that the ISI-MIP method includes dependencies between some variables. That is, to correct some of the variables (maximum/minimum temperatures and eastward/northward wind components) others are needed (mean temperature and windspeed). Then, this method can not be included in the biasCorrection function and we should use the isimip function.

```R
# We estimate the unbiased simulation: ISI-MIP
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
5. White, R. H. and Toumi, R. (2013) The limitations of bias correcting regional climate model inputs, Geophysical Research Letters, 40, 29072912, doi:10.1002/grl.50612, http://onlinelibrary.wiley.com/doi/10.1002/
grl.50612/abstract.
6. Maraun, D. (2013) Bias Correction, Quantile Mapping, and Downscaling: Revisiting the Inflation Issue, Journal of Climate, 26, 2137–2143, doi:10.1175/JCLI-D-12-00821.1, http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-12-00821.1.
7. Wetterhall, F., Pappenberger, F., He, Y., Freer, J. and Cloke, H.L. (2012) Conditioning model output statistics of regional climate model precipitation on circulation patterns, Nonlin. Processes Geophys., 19, 623–633, doi:10.5194/npg-19-623-2012, http://www.nonlin-processes-geophys.net/19/623/2012/.

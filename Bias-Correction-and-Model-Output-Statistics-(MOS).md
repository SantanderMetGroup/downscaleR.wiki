This section describes two approaches used to post-process and calibrate the direct output of the numerical modeling: Bias correction techniques and Model Output Statistics. As a difference with the Perfect Prog approach, these two methodologies correct directly the target variable from the GCM (or RCM) output, e.g. precipitation, using the corresponding local observations at a desired number of stations (or at a regular grid of interpolated observations).

Other packages for bias correction:

https://github.com/pacificclimate/ClimDown

https://cran.r-project.org/web/packages/qmap

## Bias Correction:

Bias Correction (BC) techniques work with the predicted and observed PDFs/CDFs and, thus, do not preserve the original  temporal correspondence of the model output. These techniques have became popular in the last decade due to their simplicity and straightforward application; however, several limiting problems have been recently identified for these methods (White and Toumi, 2013; Maraun, 2013). In order to alleviate some of these problems, a number of extensions have been recently published. For instance, to avoid stationarity, BC techniques conditioned on weather types have been recently introduced, showing that they are more sensitive to possible shifts in the large-scale circulation during the projection period (Wetterhall et al., 2012).

In the [downscaleR R-package](https://github.com/SantanderMetGroup/downscaleR/), the user can find the standard bias correction techniques used in the literature (scaling factors and qq-map) as well as other recently published extensions of these techniques (e.g. the multi-variable bias-correction ISI-MIP method, Hempel et al. 2013). In the case of precipitation, an additional parametric qqmap method (Piani) is also available and a frequency adaptation is implemented in all versions of qqmap to alleviate the problem that arise when the dry day frequency in the raw model output is larger than in the observations (Wilcke et al. 2013). 

The bias correction methods implemented in downscaleR are included in the functions `biasCorrection` and `isimip`. These two functions work with the object obtained loading [Observations](https://github.com/SantanderMetGroup/loadeR/wiki/Standard%20%28ASCII%29%20format%20for%20station%20data) and/or [Simulations](https://github.com/SantanderMetGroup/loadeR/wiki/Dataset%20definition%20and%20loading%20local%20grid%20data) with the [loadeR](https://github.com/SantanderMetGroup/loadeR) or the [ECOMS-UDG R-access](https://github.com/SantanderMetGroup/loadeR.ECOMS) packages, which provide the data in the format required for the input arguments of the above functions:
* `y`: A grid or station data containing the observed climate data for the training period
* `x`: A grid containing the simulated climate by the model for the same variable `y` for the training period.
* `newdata`: A grid containing the simulated climate for the variables used in `x`, but considering the test/projection period.

### Function `biasCorrection`

The application of different methods in `biasCorrection` is controlled by argument `method`, and available options are:

* **Delta** (`method = "delta"`)
* **Scaling** (`method = "scaling"`)
* **Empirical Quantile Mapping (eQM)** (`method = "eqm"`)
* **Parametric Quantile Mapping: gamma distribution (gQM)** (`method = "pqm"`)
* **Special case of Parametric Quantile Mapping: gamma and Generalized Pareto Distribution (gpQM)** (`method = "gpqm"`)

Each method is documented in detail in the corresponding help document of the function:

```r
?biasCorrection
```

In addition to parameters `y`, `x` and `newdata`, other arguments that allow multiple configurations for bias correction are the following:

method Current accepted values are \code{"eqm"}, \code{"delta"},
#'  \code{"scaling"}, \code{"pqm"} and \code{"gpqm"} \code{"variance"},\code{"loci"} and \code{"ptr"}. See details.
#' @param precipitation Logical indicating if the data to be corrected is precipitation data.
#' @param cross.val Should cross-validation be performed? methods available are leave-one-out ("loo") 
#' and k-fold ("kfold") on an annual basis. The default option ("none") does not perform cross-validation.
#' @param folds Only requiered if cross.val = "kfold". A list of vectors, each containing the years to be grouped in 
#' the corresponding fold.
#' @param wet.threshold The minimum value that is considered as a non-zero precipitation. Ignored for
#'  \code{varcode} values different from \code{"pr"}. Default to 1 (assuming mm). See details on bias correction for precipitation.
#' @param window vector of length = 2 (or 1) specifying the time window width used to calibrate and the 
#' target days (days that are being corrected). If the window length = 1, the window width is no larger than the 
#' target days. The window is centered on the target day/s (window width >= target days). 
#' Default to \code{NULL}, which considers the whole period available.
#' 
#' @param scaling.type Character indicating the type of the scaling method. Options are \code{"additive"} (default)
#' or \code{"multiplicative"} (see details). This argument is ignored if \code{"scaling"} is not 
#' selected as the bias correction method.
#' @param  fitdistr.args Further arguments passed to function \code{\link[MASS]{fitdistr}} 
#' (\code{densfun}, \code{start}, \code{...}). Only used when applying the "pqm" method 
#' (parametric quantile mapping). Please, read the \code{\link[MASS]{fitdistr}} help 
#' document  carefully before setting the parameters in \code{fitdistr.args}.
#' @param n.quantiles Integer indicating the number of quantiles to be considered when method = "eqm". Default is NULL, 
#' that considers all quantiles, i.e. \code{n.quantiles = length(x[i,j])} (being \code{i} and \code{j} the coordinates in a single location).
#' @param extrapolation Character indicating the extrapolation method to be applied to correct values in  
#' \code{newdata} that are out of the range of \code{x}. Extrapolation is applied only to the \code{"eqm"} method, 
#' thus, this argument is ignored if other bias correction method is selected. Default is \code{"none"} (do not extrapolate).
#' @param theta numeric indicating  upper threshold (and lower for the left tail of the distributions, if needed) 
#' above which precipitation (temperature) values are fitted to a Generalized Pareto Distribution (GPD). 
#' Values below this threshold are fitted to a gamma (normal) distribution. By default, 'theta' is the 95th 
#' percentile (5th percentile for the left tail). Only for \code{"gpqm"} method.
#' @param join.members Logical indicating whether members should be corrected independently (\code{FALSE}, the default),
#'  or joined before performing the correction (\code{TRUE}). It applies to multimember grids only (otherwise ignored).


For worked examples of each method go to section [3.1.](https://github.com/SantanderMetGroup/downscaleR/wiki/Simple-application-of-the-methods).



* **The multi-variable ISI-MIP method**
Recently,  [Hempel et al.2013](http://www.earth-syst-dynam.net/4/219/2013/esd-4-219-2013.pdf) proposed a new bias correction methodology within the ISI-MIP Project, the first Inter-Sectoral Impact Model Intercomparison Project, funded by the German Federal Ministry of Education and Research (BMBF). This method has been developed to preserve the change signal (trend, climate change signal, etc.) and can be applied to several variables (precipitation, mean, maximum and minimum temperature, windspeed and eastward/northward components, radiation, pressure and humidity). The main difference with the rest of bias correction methods shown previously is that the ISI-MIP method includes dependencies between some variables. That is, to correct some of the variables (maximum/minimum temperatures and eastward/northward wind components) others are needed (mean temperature and windspeed). Then, this method can not be included in the biasCorrection function and we should use the isimip function.

## References
1. R.A.I. Wilcke, T. Mendlik and A. Gobiet (2013) Multi-variable error correction of regional climate models. Climatic Change, 120, 871–887, doi:10.1007/s10584-013-0845-x
2. A. Amengual, V. Homar, R. Romero, S. Alonso, and C. Ramis (2012) A Statistical Adjustment of Regional Climate Model Outputs to Local Scales: Application to Platja de Palma, Spain. J. Climate, 25, 939–957. doi: http://dx.doi.org/10.1175/JCLI-D-10-05024.1 
3. C. Piani, J. O. Haerter and E. Coppola (2009) Statistical bias correction for daily precipitation in regional climate models over Europe, Theoretical and Applied Climatology, 99 (1-2), 187-192, doi: 10.1007/s00704-009-0134-9
4. S. Hempel, K. Frieler, L. Warszawski, J. Schewe, and F. Piontek (2013) A trend-preserving bias correction – the ISI-MIP approach. Earth Syst. Dynam., 4, 219–236, doi:10.5194/esd-4-219-2013
5. White, R. H. and Toumi, R. (2013) The limitations of bias correcting regional climate model inputs, Geophysical Research Letters, 40, 29072912, doi:10.1002/grl.50612, http://onlinelibrary.wiley.com/doi/10.1002/grl.50612/abstract.
6. Maraun, D. (2013) Bias Correction, Quantile Mapping, and Downscaling: Revisiting the Inflation Issue, Journal of Climate, 26, 2137–2143, doi:10.1175/JCLI-D-12-00821.1, http://journals.ametsoc.org/doi/abs/10.1175/JCLI-D-12-00821.1.
7. Wetterhall, F., Pappenberger, F., He, Y., Freer, J. and Cloke, H.L. (2012) Conditioning model output statistics of regional climate model precipitation on circulation patterns, Nonlin. Processes Geophys., 19, 623–633, doi:10.5194/npg-19-623-2012, http://www.nonlin-processes-geophys.net/19/623/2012/.
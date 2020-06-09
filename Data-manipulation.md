[`downscaleR`](https://github.com/SantanderMetGroup/downscaleR) builds on the data structures of the [climate4R](http://www.meteo.unican.es/en/climate4R) bundle (point and grid data). The manipulation and transformation functions for these data structures are packed in [`transformeR`](https://github.com/SantanderMetGroup/transformeR), which allows to easily perform typical climate data postprocessing in a flexible way, including:
* Spatial and temporal subsetting and aggregation
* Regridding and interpolation
* Detrending and application of different time filters
* EOF/PCA analysis
* Clustering and weather typing (soon available).
* etc.

It also contains several (`data(package = "climate4R.datasets")`, note that the package [climate4R.datasets](https://github.com/SantanderMetGroup/climate4R.datasets) must be installed) and provides parallel computing support and different internal utilities for the R package [`downscaleR`](https://github.com/SantanderMetGroup/downscaleR). For details and worked examples on the use of `transformeR` go to the corresponding [wiki](https://github.com/SantanderMetGroup/transformeR/wiki).  

***
**NOTES**:
 1. The utilities in `transformeR` were formerly part of `downscaleR` (up to v1.3-4). Since `downscaleR` v2.0-0, these are in `transformeR` and `downscaleR` is strictly aimed to statistical downscaling and bias correction.
 2. The example datasets were part of `transformeR` in former versions, but are now included in a dedicated package: [climate4R.datasets](https://github.com/SantanderMetGroup/climate4R.datasets)
***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/downscaleR/wiki)



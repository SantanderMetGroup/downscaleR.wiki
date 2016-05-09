# Grid aggregation

Grids can be aggregated along any of their dimensions using the function `aggregateGrid`.

The aggregation functions are specified in the form of a named list of the type `FUN = "function", ...`, where `...` stands for further arguments the can be passed to `FUN`. This allows for a flexible definition of aggregation functions, that are internally passed to `tapply` to undertake the aggregation. Note that the name of the function is indicated as a character string. Several examples follow:

## Temporal aggregation

Aggregate grid has different arguments to control how the temporal aggregation is performed. The arguments `aggr.d`, `aggr.m` and `aggr.y` are used to indicate the temporal aggregation function to obtain daily, monthly and annual data respectively. To annually or monthly aggregate data, `aggr.d` and/or `aggr.m` functions are specified. Aggregations need to be specified from bottom to top, so for instance, if the data in the grid is sub-daily and `aggr.d` is not specified, an error will be given for monthly or annual aggregation requests. Similarly, annual aggregations require a previous specification of daily and monthly aggregation, when applicable. Special attributes in the Variable component indicate the aggregation undertaken.

In this example, daily precipitation data is loaded and the annual accumulated precipitation (sum of the daily precipitation) is obtained:

```r
data(NCEP_Iberia_tp)
```
* Obtaining the annual accumulated precipitation:

```r
tp_annual <- aggregateGrid(NCEP_Iberia_tp, aggr.d = list(FUN = "sum", na.rm = TRUE),
                                           aggr.m = list(FUN = "sum", na.rm = TRUE),
                                           aggr.y = list(FUN = "sum", na.rm = TRUE))


## Data is already daily: 'aggr.d' option was ignored.
## [2016-05-09 10:31:50] Performing monthly aggregation...
## [2016-05-09 10:31:50] Done.
## [2016-05-09 10:31:50] Performing annual aggregation...
## [2016-05-09 10:31:50] Done.
```

The message returned by the function reports that the input data is not sub-daily, being the daily aggregation option ignored.


Note that the aggregation is done by steps, this is, data is first monthly aggregated and then annually. In this case, becasue we are applying the same aggregation function in all steps, we can directly perform the annual aggregation from daily data:

```r
tp_annual <- timeAggregation(NCEP_Iberia_tp, list(FUN = "sum", na.rm = TRUE))

## [2016-05-09 10:33:42] Performing annual aggregation...
## [2016-05-09 10:33:42] Done.
```

To obtain monthly data, argument `aggr.y` is omitted:

```r
tp_monthly <- aggregateGrid(NCEP_Iberia_tp, aggr.m = list(FUN = "sum", na.rm = TRUE))

## [2016-05-09 10:35:47] Performing monthly aggregation...
## [2016-05-09 10:35:47] Done.
```

Monthly data can be also the input:

```r
tp_annual <- aggregateGrid(tp_monthly, aggr.y = list(FUN = "sum", na.rm = TRUE))

## [2016-05-09 10:36:56] Performing annual aggregation...
## [2016-05-09 10:36:56] Done.
```

```r
# Plots of the daily and annual precipitation
par(mfrow = c(1,2))
plotMeanGrid(NCEP_Iberia_tp)
plotMeanGrid(tp_annual)
par(mfrow = c(1,1))
```
![](http://meteo.unican.es/work/downscaler/wiki/figs/Manipulation14.png)


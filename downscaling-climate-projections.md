```r
ncep <- makeMultiGrid(NCEP_Iberia_hus850, NCEP_Iberia_psl, NCEP_Iberia_ta850)
cmip5 <- list(CMIP5_Iberia_hus850, CMIP5_Iberia_psl, CMIP5_Iberia_ta850)
cmip5 <- lapply(cmip5, function(x) interpGrid(x, getGrid(ncep)))
cmip5 <- makeMultiGrid(cmip5)
```


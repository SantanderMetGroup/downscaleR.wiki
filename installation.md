For the latest stable release, the recommended installation procedure is to use the `install_github` command from the devtools R package. 
```R
￼devtools::install_github(c("SantanderMetGroup/downscaleR.java","SantanderMetGroup/downscaleR"))
```
Note that the auxiliary package `downscaleR.java` is first installed. It contains the netCDF-Java API internally used by `downscaleR`.

If your current installed version is not the most recent one, a warning message will be prompted on package load. 

An historic log of former versions and changes can be found [here](https://github.com/SantanderMetGroup/downscaleR/releases).
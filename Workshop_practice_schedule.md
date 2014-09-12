![](http://www.meteo.unican.es/files/logos/logo_specs.png) 
### SPECS Seasonal forecasting and downscaling hands-on training workshop
(Santander, Spain, 8-12 Sep 2014)


# Demos and Practices schedule

This is the schedule of the demos and practices to be held during the workshop. The R packages used for each practice in the second part of the course are indicated in boldface in parenthesis.

### PART I. An introduction to R for climate data analysis 

    | Monday 8     | Tuesday 9   |
--- | ------------ | ----------- |
MORNING   | [Quick R start Manual](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/R_manual.pdf)     | <ol><li>[DEMO: Introduction to R objects](https://github.com/SantanderMetGroup/downscaleR/wiki/Inspecting-R-Objects)</li><li>[OO-Reference](http://adv-r.had.co.nz/OO-essentials.html)</li></ol> |
AFTERNOON | [PRACTICE: using a climate data object](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/R_demo1.html)  | [PRACTICE: Weather generators](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/R_demo2_WG.html)   |

***

### PART II. Hands-on training on data access, bias correction and statistical downscaling

     | Wednesday 10 | Thursday 11 | Friday 12 |
---- | ------------ | ----------- | ----------|
MORNING| <ol><li>[DEMO: Creation of a dataset (**downscaleR)**](https://github.com/SantanderMetGroup/downscaleR/wiki/Creating-a-dataset)</li><li>[DEMO: Accessing ECOMS-UDG datasets (**ecomsUDG.Raccess**)](http://meteo.unican.es/ecoms-udg/RPackage/Examples)</li> <li>[DEMO: Validating and Visualizing ECOMS-UDG datasets (**ecomsUDG.Raccess**)](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/R_practice_BC.html)</li> |  [DEMO: Bias correction (**downscaleR**)](http://meteo.unican.es/work/downscaler/GitHubWiki_downscaleR/WORKSHOP_SPECS/DEMO_R_intro/R_demo3_BC.html)  | <ol><li>[DEMO: perfect-prog downscaling (**downscaleR**)](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_demo)</li><li>[PRACTICE: forecast downscaling (**downscaleR** + **ecomsUDG.Raccess**)](https://github.com/SantanderMetGroup/downscaleR/wiki/analog_practice)</li></ol>|
AFTERNOON| PRACTICE: Drift analysis (**ecomsUDG.Raccess**)| [PRACTICE: bias correction (**downscaleR** + **ecomsUDG.Raccess**)](https://github.com/SantanderMetGroup/downscaleR/wiki/Bias_Correction_practice) | <ol><li> [DEMO (**esd**)](http://meteo.unican.es/work/downscaler/aux/esd_data/specs-examples.R)</li><li>[PRACTICE (**esd**)](http://meteo.unican.es/work/downscaler/aux/esd_data/specs-exercise.R)</li></ol>|

## `esd` auxiliary R data

To load the example R datasets:

```R
load(url("http://meteo.unican.es/work/downscaler/aux/esd_data/es.rda"), verbose = TRUE)
load(url("http://meteo.unican.es/work/downscaler/aux/esd_data/Pr.spain.rda"), verbose = TRUE)
load(url("http://meteo.unican.es/work/downscaler/aux/esd_data/slp.ncep.rda"), verbose = TRUE)
load(url("http://meteo.unican.es/work/downscaler/aux/esd_data/SST.rda"), verbose = TRUE)
load(url("http://meteo.unican.es/work/downscaler/aux/esd_data/Tx.spain.rda"), verbose = TRUE)
```

[Link to `ncdf`package home page](http://cirrus.ucsd.edu/~pierce/ncdf/) 



***
[Link to the ECOMS-UDG wiki](http://meteo.unican.es/ecoms-udg)
***

## Internet connection details

There is a special user and password created for the SPECS training course.
* Username: SPECS
* Password: SPECS2645

Please follow [this link](https://sdei.unican.es/Paginas/servicios/red_acceso/wifi_eng_guest.aspx) for login instructions.

Due to the problems with the UNICAN-i Wi-Fi, we have installed another Wi-Fi named _**SPECS**_. The password of this network is _**SPECS2645**_. Then, we can use one of the three Wi-Fi available: UNICAN-i, eduroam or SPECS.




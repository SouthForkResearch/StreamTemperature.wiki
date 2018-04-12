# **Spatially-explicit stream temperature modeling**
This repository includes R code used to model stream temperature in watersheds in the Interior Columbia River Basin.
![ICRB1.png](https://github.com/SouthForkResearch/StreamTemperature/blob/master/images/ICRB_basins.png)
## **Overview**

Although water temperature is important to stream biota, it’s difficult to collect in a spatially and temporally continuous fashion. We have developed two kinds of models that can easily be used to estimate stream temperature within watersheds.  Our newest model uses several years of temperature logger data and a suite of temporal and spatial variables to create a model that can be used to *predict* stream temperature outside of the range of temperature monitoring. We have also generated an extensive library of stream temperature models for 2011-2017 that utilize the Land Surface Temperature Modeling approach described below.  Model outputs, code, and movies for this model are also available from this repository. 

## Predictive Stream Temperature Models
These models depend on a suite of climatic and spatial variables to make predictions outside the temporal extent of logger coverage and thus extend spatiotemporal time series of stream temperature data. They are fit across multiple years of monitoring data to parameterize the effects of inter and intra annual climate variability on stream temperature. They can then be used to make daily predictions for any year.

To date, data from 2011-2017 has been used to predict daily in-stream temperature means as early as 1997. This model was developed by Jared Siegel (SFR) in 2017 and results to date are currently being prepared for a manuscript.  A powerpoint summary of the model is available [here]() and model results and movies for the Wenatchee, Tucannon, and Middle Fork John Day will be posted online in summer 2018.


## Land Surface Temperature Models
Since 2012 we have used remotely-sensed Land Surface Temperature [LST] data from the MODIS platform to estimate stream temperature for every confluence-to-confluence reach in Interior Columbia River Basin [ICRB] watersheds. Summaries of hourly water temperature data from stream temperature loggers are used as response metrics and for model parameterization and validation. Current models use LST, Julian day, discharge, and elevation as predictor variables and water temperature as the response variable, and are split by year and season based on the annual maximum temperature within the year. This approach generates robust estimates of stream temperature through time for broad spatial regions for which there is only spatially and temporally patchy observational data. [McNyset et al. 2015](https://doi.org/10.3390/w7126660)

Model inputs/outputs are described below. Links to code, data, and model output for the basins we have included thus far can be found on each basin's wiki page (links below, or on the sidebar --->). 

We've developed some [model output visualization tools](https://github.com/SouthForkResearch/StreamTemperature/wiki/Model-visualization-tools), and you can check out our [Youtube channel](https://www.youtube.com/channel/UCSn8_gq--OyVA9EhFDECBFg) for time-series animations of the model output. 
 
## **Inputs**

### Temperature logger data:
+ Water temperature data as 8-day mean mean/mean min/mean max (starting 1 Jan in each year). 
+ All data are reviewed to remove common anomalies in water temperature data, such as leading and tailing air temperature readings, drying during low flow periods and burial in sediments. 

### Land Surface Temperature [LST]:
+  MODIS 8-day LST (MOD11A2 v005) at 1 km2 spatial resolution from NASA’s Earth Observing System Data and Information System (http://reverb.echo.nasa.gov).
+  Time series gaps sometimes occur in LST due to atmospheric conditions and satellite location and function. Missing LST values are interpolated (using the cubic spline function from the zoo package (spline.na) works well. (http://zoo.r-forge.r-project.org/))


### Networks:
+  Vector coverages of stream segments for the included basins 
+  Continuous Reach Contributing Area [RCA] polygon from the network
+  Min elevation for each RCA

## **Output**
+    8-day estimates of mean stream temperature for every reach in the network as a .dbf table and network shapefile
+    Model parameter coefficients as .csv table
+    Model diagnostics output to screen
+    Model quality metrics as .csv table
+    Prediction error at each site/day as .csv table, .dbf table, and point shapefile
+    Animation of temperature estimates and error rates on the network, and annual basin mean profile (as mpeg)
+    Image of the the above for each time step.

## Output by basin:

### [Asotin](https://github.com/SouthForkResearch/StreamTemperature/wiki/Asotin-River)

### [Entiat](https://github.com/SouthForkResearch/StreamTemperature/wiki/Entiat-River)

### [John Day](https://github.com/SouthForkResearch/StreamTemperature/wiki/John-Day-River)

### [Lemhi](https://github.com/SouthForkResearch/StreamTemperature/wiki/Lemhi-River)

### [Lower Clearwater](https://github.com/SouthForkResearch/StreamTemperature/wiki/Lower-Clearwater-River)

### [Methow](https://github.com/SouthForkResearch/StreamTemperature/wiki/Methow-River)

### [Minam/Wallowa](https://github.com/SouthForkResearch/StreamTemperature/wiki/Minam-Wallowa-River)

### [Middle Fork Salmon/Panther Creek](https://github.com/SouthForkResearch/StreamTemperature/wiki/Middle-Salmon---Panther-Creek)

### [Pahsimeroi](https://github.com/SouthForkResearch/StreamTemperature/wiki/Pahsimeroi-River)

### [Secesh](https://github.com/SouthForkResearch/StreamTemperature/wiki/Secesh-River)

### [South Fork Salmon](https://github.com/SouthForkResearch/StreamTemperature/wiki/South-Fork-Salmon-River)

### [Tucannon](https://github.com/SouthForkResearch/StreamTemperature/wiki/Tucannon-River)

### [Upper Grande Ronde](https://github.com/SouthForkResearch/StreamTemperature/wiki/Upper-Grande-Ronde-River)

### [Upper Salmon](https://github.com/SouthForkResearch/StreamTemperature/wiki/Upper-Salmon-River)

### [Wenatchee](https://github.com/SouthForkResearch/StreamTemperature/wiki/Wenatchee-River)

### [Yankee Fork](https://github.com/SouthForkResearch/StreamTemperature/wiki/Yankee-Fork-River)

## Output by metric: 
### [8-day mean annual stream temperature](https://github.com/SouthForkResearch/StreamTemperature/wiki/8-day-mean-annual-stream-temperature)

### [8-day minimum stream temperature](https://github.com/SouthForkResearch/StreamTemperature/wiki/8-day-minimum-stream-temperature)

### [8-day maximum stream temperature](https://github.com/SouthForkResearch/StreamTemperature/wiki/8-day-maximum-stream-temperature)

### [Summer mean and max potential stream temperature under vegetation restoration](https://github.com/SouthForkResearch/StreamTemperature/wiki/Potential-stream-temperature)

#### Contact Carol Volk at carol -at- southforkresearch.org
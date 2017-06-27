## **Overview**

Although water temperature is important to stream biota, it’s difficult to collect in a spatially and temporally continuous fashion.  We use remotely-sensed Land Surface Temperature [LST] data from the MODIS platform to estimate 8-day maximum stream temperature for every confluence-to-confluence reach in select Interior Columbia River Basin [ICRB] watersheds.  8-day summaries of hourly water temperature data from stream temperature loggers are used as model response metrics and for model parameterization and validation. Current models use LST, Julian day, and elevation as predictor variables and water temperature as the response variable, and are split by season based on the annual maximum temperature within the summer season. This approach generates robust estimates of stream temperature through time for broad spatial regions for which there is only spatially and temporally patchy observational data.  (McNyset et al. 2015)
 
## **Pre-Processing**

### Temperature logger data:
+ Summarize water temperature data as 8-day maximums (starting 1 Jan in each year). 
+ Review all data to remove common anomalies in water temperature data, such as leading and tailing air temperature readings, drying during low flow periods and burial in sediments. 

### Land Surface Temperature [LST]:
+  Download MODIS 8-day LST (MOD11A2 v005) at 1 km2 spatial resolution from NASA’s Earth Observing System Data and Information System (http://reverb.echo.nasa.gov).
+  Time series gaps sometimes occur in LST due to atmospheric conditions and satellite location and function. Interpolate missing LST values (the cubic spline function from the zoo package (spline.na) works well. (http://zoo.r-forge.r-project.org/))


### Networks:
+  Generate vector coverages of stream segments for the included basins 
+  Produce a continuous Reach Contributing Area [RCA] polygon from the network
+  Summarize elevation for each RCA (as either a mean, or the minimum at the bottom of the segment)
 

## **Output**
+    8-day estimates of max stream temperature for every reach in the network as a .dbf table and network shapefile
+    Model parameter coefficients as .csv table
+    Model diagnostics output to screen
+    Model quality metrics as .csv table
+    Prediction error at each site/day as .csv table, .dbf table, and point shapefile
+    Animation of temperature estimates and error rates on the network, and annual basin mean profile (as mpeg)
+    Image of the the above for each time step.  For example:
![030.png](https://bitbucket.org/repo/nLkEab/images/1847414731-030.png)


## Code links

[Asotin 2012 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Aso_2012_Mx.Rmd)

[Asotin 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Aso_2013_Mx.Rmd)

[Lemhi 2011 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Lemhi.2011.max.7z)

[Methow 2011 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Methow.2011.max.7z)

[Methow 2012 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Methow.2012.max.7z)

[Methow 2013 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Methow.2013.max.7z)

[Mid-Salmon / Panther Creek 2011 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Panth_2011_Mx.Rmd)

[Mid-Salmon / Panther Creek 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/MSal_Panther_2013_Max.Rmd)

[Minam / Wallowa 2014 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2014_Max.Rmd)

[Minam / Wallowa 2015 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2015_Max.Rmd)

[Pahsimeroi 2011 8-day mean](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Pahs_2011_Mn.Rmd)

[Pahsimeroi 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Pahs_2013_Mx.Rmd)

[Secesh 2011 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Secesh.2011.max.7z)

[Secesh 2012 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Secesh.2012.max.7z)

[Secesh 2013 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Secesh.2013.max.7z)

[Tucannon 2011 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Tuc_2011_Max.Rmd)

[Tucannon 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Tuc_2013_Max.Rmd)

[Upper Grande Ronde 2011 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2011_Mx.Rmd)

[Upper Grande Ronde 2012 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2012_Mx.Rmd)

[Upper Grande Ronde 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2013_Mx.Rmd)

[Upper Grande Ronde 2015 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2015_Max.Rmd)

[Upper Salmon 2011 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/USal_2011_Mx.Rmd)

[Upper Salmon 2012 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/USal_2012_Mx.Rmd)

[Upper Salmon 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/USal_2013_Mx.Rmd)

[Wenatchee 2011 8-day max](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Wenatchee.2011.max.7z)

[Wenatchee 2012 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2012_Mx.Rmd)

[Wenatchee 2013 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2013_Mx.Rmd)

[Wenatchee 2014 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2014_Max.Rmd)

[Wenatchee 2015 8-day max](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2015_Max.Rmd)

## Video links

[Asotin 2012 8-day max](https://youtu.be/gr4ZpUN42wA)

[Asotin 2013 8-day max](https://youtu.be/YyJ0IgXiMCo)

[Lemhi 2014 8-day max](https://youtu.be/N0bXl4Zn19E)

[Methow 2011 8-day max](https://youtu.be/goBgEqloqDA)

[Mid-Salmon / Panther Creek 2013 8-day max](https://youtu.be/wMQiORAxi3Q)

[Minam / Wallowa 2014 8-day max](https://youtu.be/bOLWPxgBd_s)

[Minam / Wallowa 2015 8-day max](https://youtu.be/yKZ55TAJLhI)

[Pahsimeroi 2011 8-day max](https://youtu.be/w_ZrnqvYHGw)

[Pahsimeroi 2013 8-day max](https://youtu.be/JPYP_meWwKA)

[Secesh 2011 8-day max](https://youtu.be/wX5qyduDuoI)

[Tucannon 2011 8-day max](https://youtu.be/5EVBdzxrhaQ)

[Tucannon 2013 8-day max](https://youtu.be/boG3SoCoovQ)

[Upper Grande Ronde 2011 8-day max](https://youtu.be/VILHtoquAVI)

[Upper Grande Ronde 2015 8-day max](https://youtu.be/ECaGBz6C29k)

[Upper Salmon 2011 8-day max](https://youtu.be/Lu5gHW-PgGE)

[Upper Salmon 2013 8-day max](https://youtu.be/bURzxV5uv2c)

[Wenatchee 2011 8-day max](https://youtu.be/ir-3d8qoYgs)

[Wenatchee 2012 8-day max](https://youtu.be/nXUXA-8-50E)

[Wenatchee 2013 8-day max](https://youtu.be/RMZFezAxALk)

[Wenatchee 2014 8-day max](https://youtu.be/wRkMQYe2ylo)

[Wenatchee 2015 8-day max](https://youtu.be/Ke5frToXnxo)

[Yankee Fork 2013 8-day max](https://youtu.be/M6YDZkOW13I)
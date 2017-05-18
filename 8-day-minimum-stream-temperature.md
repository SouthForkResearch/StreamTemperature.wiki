## **Overview**

Although water temperature is important to stream biota, it’s difficult to collect in a spatially and temporally continuous fashion.  We use remotely-sensed Land Surface Temperature [LST] data from the MODIS platform to estimate 8-day minimum stream temperature for every confluence-to-confluence reach in select Interior Columbia River Basin [ICRB] watersheds.  8-day summaries of hourly water temperature data from stream temperature loggers are used as daily model response metrics and for model parameterization and validation. Current models use LST, Julian day, and elevation as predictor variables and water temperature as the response variable, and are split by season based on the annual minumum temperature within the winter season. This approach generates robust estimates of stream temperature through time for broad spatial regions for which there is only spatially and temporally patchy observational data.  (McNyset et al. 2015)
 
## **Pre-Processing**

### Temperature logger data:
+ Summarize water temperature data as 8-day minimums. 
+ Review all data to remove common anomalies in water temperature data, such as leading and tailing air temperature readings, drying during low flow periods and burial in sediments. 

### Land Surface Temperature [LST]:
+  Download MODIS 8-day LST (MOD11A2 v005) at 1 km2 spatial resolution from NASA’s Earth Observing System Data and Information System (http://reverb.echo.nasa.gov).
+  Time series gaps sometimes occur in LST due to atmospheric conditions and satellite location and function. Interpolate missing LST values (the cubic spline function from the zoo package (spline.na) works well. (http://zoo.r-forge.r-project.org/))


### Networks:
+  Generate vector coverages of stream segments for the included basins 
+  Produce a continuous Reach Contributing Area [RCA] polygon from the network
+  Summarize elevation for each RCA (as either a mean, or the minimum at the bottom of the segment)
 

## **Output**
+    8-day estimates of minimum stream temperature for every reach in the network as a .dbf table and network shapefile
+    Model parameter coefficients as .csv table
+    Model diagnostics output to screen
+    Model quality metrics as .csv table
+    Prediction error at each site/day as .csv table, .dbf table, and point shapefile
+    Animation of temperature estimates and error rates on the network, and annual basin mean profile (as mpeg)
+    Image of the the above for each time step.  For example:
![028.png](https://bitbucket.org/repo/nLkEab/images/356146598-028.png)

## Code links
[Entiat 2012-2013 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Locked/LST.8day.processing.and.modeling.winter.Min.Ent.12_13.r.7z)

[Lemhi 2013 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Lemhi_2013_Min.Rmd)

[Lemhi 2015 8-day minimum]()

[Mid-Salmon/Panther Creek 2011 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Panth_2011_Min.Rmd)

[Mid-Salmon/Panther Creek 2013 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/MSal_Panther_2013_Min.Rmd)

[Minam / Wallowa 2014 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2014_Min.Rmd)

[Minam / Wallowa 2015 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2015_Min.Rmd)

[Pahsimeroi 2013 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Pahs_2013_Min.Rmd)

[Upper Grande Ronde 2015 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2015_Min.Rmd)

[Upper Salmon 2013 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/USal_2013_Min.Rmd)

[Wenatchee 2012 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2012_Min.Rmd)

[Wenatchee 2013-2014 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Locked/LST.8day.processing.and.modeling.winter.Min.Wen.13_14.r.7z)

[Wenatchee 2013 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2013_Min.Rmd)

[Wenatchee 2014 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2014_Min.Rmd)

[Wenatchee 2015 8-day minimum](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2015_Min.Rmd)


## Video links

[Entiat winter 2012-2013 8-day minimum](https://youtu.be/7dP9w3ER-RM)

[Entiat winter 2013-2014 8-day minimum](https://youtu.be/cm_fl0DarCQ)

[Entiat winter 2014-2015 8-day minimum](https://youtu.be/SkZxtQmPidI)

[Lemhi 2013 8-day minimum](https://youtu.be/MBnuEh4ySOM)

[Lemhi 2015 8-day minimum](https://youtu.be/rvqm_ZGz5sc)

[Mid-Salmon/Panther Creek 2011 8-day minimum](https://youtu.be/Dra6DgtCCl4)

[Mid-Salmon/Panther Creek 2013 8-day minimum](https://youtu.be/bfU0ZXRMF_Y)

[Minam / Wallowa 2014 8-day minimum](https://youtu.be/m2R7gw6FEok)

[Minam / Wallowa 2015 8-day minimum](https://youtu.be/ou6iLsv9fNM)

[Pahsimeroi 2013 8-day minimum](https://youtu.be/TYnN8E1AOA4)

[Tucannon winter 2011-2012 8-day minimum](https://youtu.be/s--lN7yVXJA)

[Tucannon winter 2012-2013 8-day minimum](https://youtu.be/SaI-p7zYzpk)

[Tucannon winter 2013-2014 8-day minimum](https://youtu.be/qeY8Ld5HNP4)

[Upper Grande Ronde 2015 8-day minimum](https://youtu.be/exTdpKQQ92s)

[Upper Salmon 2013 8-day minimum](https://youtu.be/dbBucQe5Q4w)

[Wenatchee winter 2012-2013 8-day minimum](https://youtu.be/mKkabi8Getk)

[Wenatchee winter 2013-2014 8-day minimum](https://youtu.be/oxW0jQVXUe0)

[Wenatchee winter 2014-2015 8-day minimum](https://youtu.be/5M3g8Okyw9I)

[Wenatchee 2012 8-day minimum](https://youtu.be/ARxLS7GEt80)

[Wenatchee 2013 8-day minimum](https://youtu.be/mPhmGODRQVE)

[Wenatchee 2014 8-day minimum](https://youtu.be/wvCwexZ8Ic8)

[Wenatchee 2015 8-day minimum](https://youtu.be/zDbV8lyOtvc)
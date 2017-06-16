## **Overview**

Although water temperature is important to stream biota, it’s difficult to collect in a spatially and temporally continuous fashion.  We use remotely-sensed Land Surface Temperature [LST] data from the MODIS platform to estimate 8-day mean stream temperature for every confluence-to-confluence reach in Interior Columbia River Basin [ICRB] watersheds.  8-day summaries of hourly water temperature data from stream temperature loggers are used as model response metrics and for model parameterization and validation. Current models use LST, Julian day, and elevation as predictor variables and water temperature as the response variable, and are split by year and season based on the annual maximum temperature within the year. This approach generates robust estimates of stream temperature through time for broad spatial regions for which there is only spatially and temporally patchy observational data.  (McNyset et al. 2015)
 
## **Pre-Processing**

### Temperature logger data:
+ Summarize water temperature data as 8-day means (starting 1 Jan in each year). 
+ Review all data to remove common anomalies in water temperature data, such as leading and tailing air temperature readings, drying during low flow periods and burial in sediments. 

### Land Surface Temperature [LST]:
+  Download MODIS 8-day LST (MOD11A2 v005) at 1 km2 spatial resolution from NASA’s Earth Observing System Data and Information System (http://reverb.echo.nasa.gov).
+  Time series gaps sometimes occur in LST due to atmospheric conditions and satellite location and function. Interpolate missing LST values (the cubic spline function from the zoo package (spline.na) works well. (http://zoo.r-forge.r-project.org/))


### Networks:
+  Generate vector coverages of stream segments for the included basins 
+  Produce a continuous Reach Contributing Area [RCA] polygon from the network
+  Summarize elevation for each RCA

## **Output**
+    8-day estimates of mean stream temperature for every reach in the network as a .dbf table and network shapefile
+    Model parameter coefficients as .csv table
+    Model diagnostics output to screen
+    Model quality metrics as .csv table
+    Prediction error at each site/day as .csv table, .dbf table, and point shapefile
+    Animation of temperature estimates and error rates on the network, and annual basin mean profile (as mpeg)
+    Image of the the above for each time step.  For example:
![027.png](https://bitbucket.org/repo/nLkEab/images/4243587260-027.png)

## Code links

Asotin: 
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Aso_2011_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Aso_2013_Mn.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Aso_2014_Mn.Rmd)

Entiat:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Ent_2011_Mn.Rmd) [2012](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Ent.2012.7z) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Ent_2013_Mn.Rmd) [2014](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Entiat.2014.7z)

John Day:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/JD_2011_Mn.Rmd)

Lemhi:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Lemhi_2011_Mean.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Lemhi_2013_Mn.Rmd) [2014](https://bitbucket.org/krismcn/work/downloads/LST.8day.processing.and.modeling.workflow.Lemhi.2014.mn.7z)

Methow:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Met_2011_Mn.Rmd) [2012](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Met_2012_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Methow_2013_Mean.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Met_2014_Mn.Rmd)

Middle Fork Salmon / Panther Creek:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Panth_2011_Mn.Rmd) [2012](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Panth_2012_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/MSal_Panther_2013_Mn.Rmd)

Minam / Wallowa:
+ 8-day mean [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2013_Mean.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2014_Mean.Rmd) [2015](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Minam_2015_Mn.Rmd)

Pahsimeroi:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Pahs_2011_Mn.Rmd) [2012](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Pahs_2012_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Pahs_2013_Mn.Rmd)

South Fork Salmon:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/SFS_2011_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/SFS_2013_Mn.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/SFS_2014_Mn.Rmd)

Tucannon:
+ 8-day mean[2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Tuc_2011_Mean.Rmd) [2012](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Tuc_2012_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Tuc_2013_Mean.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Tuc_2014_Mean.Rmd)

Upper Grande Ronde:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2011_Mn.Rmd) [2012](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2012_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2013_Mn.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2014_Mn.Rmd) [2015](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/UGR_2015_Mn.Rmd)

Upper Salmon:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/USal_2011_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/USal_2011_Mn.Rmd)

Wenatchee:
+ 8-day mean [2011](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2011_Mn.Rmd) [2012](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2012_Mn.Rmd) [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2013_Mn.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2014_Mn.Rmd) [2015](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/Wen_2015_Mn.Rmd)

Yankee Fork:
+ 8-day mean [2013](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/YF_2013_Mn.Rmd) [2014](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Notebooks/YF_2014_Mn.Rmd)

## Video links

Asotin:
+ 8-day mean [2014](https://youtu.be/J-r2wpLOOto)

Entiat:
+ 8-day mean [2013](https://youtu.be/wPxgtRKJeKM) [2014](https://youtu.be/cKzlwjw_GPE)

John Day:
+ 8-day mean [2011](https://youtu.be/74b9vfuovBY)

John Day:
+ 8-day mean [2012](https://youtu.be/06tcy3AYqfA)

Lemhi:
+ 8-day mean [2013](https://youtu.be/n7v0RHLrPag) [2014](https://youtu.be/9oipw7bnqa0) [2015](https://youtu.be/iPRtLA18k18)

Methow:
+ 8-day mean [2012] (https://youtu.be/IcyWtr_nhqc) [2013](https://youtu.be/IcyWtr_nhqc) [2014](https://youtu.be/d9_zW20UnGk)

[Middle Fork Salmon/Panther Creek 2011 8-day mean](https://youtu.be/yXsZjUiMkHI)

[Middle Fork Salmon/Panther Creek 2012 8-day mean](https://youtu.be/fPkzTZsZSt4)

[Middle Fork Salmon/Panther Creek 2013 8-day mean](https://youtu.be/2xUpNZF-1cU)

[Minam / Wallowa 2013 8-day mean](https://youtu.be/vcort_rDefc)

[Minam / Wallowa 2014 8-day mean](https://youtu.be/Umnocf6K23Q)

[Minam / Wallowa 2015 8-day mean](https://youtu.be/ggb_lOpB1ak)

[Pahsimeroi 2011 8-day mean](https://youtu.be/p_uF0140S30)

[Pahsimeroi 2012 8-day mean](https://youtu.be/iXHY4sNHlmE)

[Pahsimeroi 2013 8-day mean](https://youtu.be/3fBrq6oBa5M)

[South Fork John Day 2014 8-day mean](https://youtu.be/5xidiANH6ec)

[South Fork Salmon 2014 8-day mean](https://youtu.be/R52DSwgCXTA)

[Tucannon 2012 8-day mean](https://youtu.be/F6rtlMezMK8)

[Tucannon 2014 8-day mean](https://youtu.be/46KmlDw55cw)

[Upper Grand Ronde 2011 8-day mean](https://youtu.be/dZ_T-5Hpyg4)

[Upper Grand Ronde 2012 8-day mean](https://youtu.be/alP17lKt4fs)

[Upper Grand Ronde 2013 8-day mean](https://youtu.be/QMgPnoHf4z8)

[Upper Grand Ronde 2014 8-day mean](https://youtu.be/aS3R4lQj35s)

[Upper Grand Ronde 2015 8-day mean](https://youtu.be/FcKvywOMpu4)

[Upper Salmon 2011 8-day mean](https://youtu.be/Lu5gHW-PgGE)

[Upper Salmon 2013 8-day mean](https://youtu.be/Cvzq-TYJsU8)

[Wenatchee 2012-2014 8-day mean](https://www.youtube.com/watch?v=ijJojnMEGTo)

[Wenatchee 2014 8-day mean](https://youtu.be/KMBEbAKXNfE)
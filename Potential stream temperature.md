
![030.png](https://github.com/SouthForkResearch/StreamTemperature/blob/master/images/Ent_cur_pot_2015.png)

## **Overview**
Resource managers are interested in the effects anthropogenic changes to the landscape have on stream temperature.  Riparian vegetation is one of the many drivers of stream water temperature; shading provides a mechanism for cooling and maintaining stream temperatures along a network. Riparian vegetation has been subject to centuries of modification and therefor has restoration potential.  It would be helpful to have some estimate of the expected change in stream temperature under vegetation restoration conditions.   To this end, we modeled stream temperature under current vegetation conditions, and then projected those models into potential conditions under restoration. Simple linear regressions of temp ~ veg height were used to estimate the potential stream temperature when the regressions were significant (p <0.05).

## **Data**

### Network stream temperature:
+  Spatially-continuous estimates of stream temperature [McNyset et al. 2015](https://doi.org/10.3390/w7126660) were used in this network-based analysis. Summary metrics were derived for each stream reach in the fish-bearing networks from the 8-day mean and max estimated stream temperatures for the included basins:  Summer mean mean, max mean, mean max, and max max. Reaches that showed a potential increase in riparian vegetation height were included in the models. We included the following ICRB basins in these analyses: [Entiat](https://github.com/SouthForkResearch/StreamTemperature/wiki/Entiat-River), [John Day](https://github.com/SouthForkResearch/StreamTemperature/wiki/John-Day-River), [Lemhi](https://github.com/SouthForkResearch/StreamTemperature/wiki/Lemhi-River), [Secesh](https://github.com/SouthForkResearch/StreamTemperature/wiki/Secesh-River), [Tucannon](https://github.com/SouthForkResearch/StreamTemperature/wiki/Tucannon-River), [Upper Grand Ronde](https://github.com/SouthForkResearch/StreamTemperature/wiki/Upper-Grande-Ronde-River), [Wenatchee](https://github.com/SouthForkResearch/StreamTemperature/wiki/Wenatchee-River), and [Yankee Fork Rivers](https://github.com/SouthForkResearch/StreamTemperature/wiki/Yankee-Fork-River). Most basins had estimates for 2011-2015.

### Riparian Vegetation data:
+  Vegetation height was used as the riparian vegetation metric included in these analyses.  Current riparian vegetation height was derived from the [National Biomass and Carbon Dataset [NBCD] 2000 project](http://whrc.org/publications-data/datasets/national-biomass-and-carbon-dataset/).  Potential vegetation height was derived from the [LANDFIRE Biophysical Settings data set and models](http://landfire.cr.usgs.gov/vegetation.php).

## **Output**
+    Actual and potential summer mean max, max max, mean mean, and max mean stream temperature for every reach in the fish-bearing network as a .csv table and network shapefile.

#### Contact Kris McNyset at kris -at- southforkresearch.org with questions or for network estimates


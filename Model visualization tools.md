## **Overview**
We've developed a couple of visualization tools to use with the estimated stream temperature model output.  These tools are Shiny apps that compile R code into an HTML interface.  They can be run using [RStudio](https://www.rstudio.com/products/RStudio/) on your desktop, or through our web interface.  

## **Exceedence Threshold Visualizer**
This app lets you see the number of days in exceedence of a temperature threshold over a selected time period within a year.  You can select the watershed, year, temperture metric, time period, temperature threshold, and network extent.  The interface/output looks like this:
![App01.png](https://github.com/SouthForkResearch/StreamTemperature/blob/master/images/Fishmetric2.png)
The output includes a stream network, graph, and table.  The darker color on the network indicates an increasing number of days above the temperature threshold for the chosen time period. The graph shows the basin-wide mean temperature for the chosen metric, with the time period and threshold indicated.  The table shows the percentage of total stream length in the network above the threshold.

It's easiest to use the online tool: 
[Webpage implementation](https://streamtemperature.shinyapps.io/temperature_exceedence_metrics/)

If you prefer to run it on your desktop: 
[Download R code](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Shiny/FishMetricsAppInProcess.r)

There is a READ ME section at the top of the script that describes how to run it.

## **Model Prediction Error for New Sites Visualizer**
If you have stream temperature logger data and you want to know how good the model estimates are at your sites, this app lets you upload your daily temperature logger data for a basin. It then summarizes it for each 8-day period, compares it to the estimated stream temperature, and then calculates the model estimation error at each logger site.  You can select the watershed and year.  The interface/output looks like this:
![App02.png](https://github.com/SouthForkResearch/StreamTemperature/blob/master/images/ErrorApp.png)
The output includes a stream network, logger site points, and a table.  The network uses the summer mean temperature for the selected year as a color ramp.  The points are sized relative to the Root Mean Squared Error [RMSE] for that site.  The logger data doesn't need to include the entire year (RMSE is calculated for whatever time period the logger data includes).  The table shows the RMSE for each site.  Sites that are in the Site XY file, but not in the Logger Data file for the selected year have "NA" RMSEs in the table.  

Online tool: [Webpage implementation](https://streamtemperature.shinyapps.io/site_model_error/)

If you prefer to run it on your desktop: [Download R code](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Shiny/ErrorApp/ErrorApp.R)



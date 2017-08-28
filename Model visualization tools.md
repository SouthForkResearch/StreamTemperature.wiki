## **Overview**
We've developed a couple of visualization tools to use with the estimated stream temperature model output.  These tools are Shiny apps that compile R code into an HTML interface.  They can be run using [RStudio](https://www.rstudio.com/products/RStudio/) on your desktop, or through our web interface.  

## **Exceedence threshold visualizer**
This app lets you see the number of days in exceedence of a temperature threshold over a selected time period within a year.  You can select the watershed, year, temperture metric, time period, temperature threshold, and network extent.  The interface/output looks like this:
![App01.png](https://github.com/SouthForkResearch/StreamTemperature/blob/master/images/Fishmetric.png)
The output includes a stream network, graph, and table.  The darker color on the network indicates an increasing number of days above the temperature threshold for the chosen time period. The graph shows the basin-wide mean temperature for the chosen metric, with the time period and threshold indicated.  The table shows the percentage of total stream length in the network above the threshold.

[Download R code](https://github.com/SouthForkResearch/StreamTemperature/blob/master/Shiny/FishMetricsAppInProcess.r)

There is a READ ME section at the top of the script that describes how to run it on your desktop

[Webpage implimentation]()

## **Model prediction error for new sites visualizer**

![App02.png](https://github.com/SouthForkResearch/StreamTemperature/blob/master/images/ErrorApp.png)




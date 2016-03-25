Welcome to the Ute-WRF wiki! This page is _obviously_ under construction.

***

**custom_domains.py** is a handy dictionary/function that returns the latitude and longitude for various subdomains you may wish to plot WRF data for. It's easy to add any domain you want by adding a new item in the dictionary. Just copy and paste on of the subdomains as a template.

![](http://home.chpc.utah.edu/~u0553130/git_hub/subdomains.png)


***



**terrain_colormap.py** is a custom made 256 colormap I like to use for terrain maps. If you set water points as an elevation of -99 then water will be blue. The tops of mountains will be brown and white, and the low plans will be green. The example below shows the HRRR model terrain with water points set to -99.
`from terrain_colormap import *`
`plt.pcolormesh(x,y,height,cmap=terrain_cmap_256())`
![HRRR domain terrain height and water mask](http://home.chpc.utah.edu/~u0553130/HRRR_WRF/model_domains.png)

**landuse_colormaps.py** is a custom colormap for different types of WRF land use categories. Supports NLCD, MODIS, and USGS.

**Colormap Hints**
There are some predefined colormaps in matplotlib, and I have created a terrain map of Utah with each. You can view them here: http://kbkb-wx-python.blogspot.com/2015/11/python-colormaps.html

***

**read_tslist.py** will read in the tslist, or time series list, for which WRF output is stored at the specified location. An example of a tslist file is found in this repository. For more info about the tslist option in WRF look [here](http://www2.mmm.ucar.edu/wrf/users/docs/user_guide_V3/users_guide_chap5.htm#timeseries). This python script can create plots like this that show all the locations in the tslist...
![](http://home.chpc.utah.edu/~u0553130/MS/TS_locations.png)



***
**time_height.py** creates a time-height plot of potential temperature, wind direction, wind speed, and mixing ratio at stations defined by the tslist. Uses the STATION.d0Y.XX files where Y is the domain number and XX is the PH, TH, UU, VV, and QV vertical profile output files.
![time_height.py](http://home.chpc.utah.edu/~u0553130/MS/timeheight/NAA_Theta-WindDir.png)


***
**time_series.py** creates a time series plot of weather observations from the MesoWest API  and WRF output from the STATION.d0Y.TS output file defined by the tslist. This version has the ability to plot up two different WRF runs to see a comparison.
![time_series.py Image](http://home.chpc.utah.edu/~u0553130/MS/timeseries/early/303/NAA_lake299.png)


***
**vert_profile.py** creates vertical profiles at a station defined from the tslist. Plots potential temperature, mixing ratio, and winds. Has the ability to plot two WRF outputs on the same plot and plot data from observed soundings.
![Vertical Profile](http://home.chpc.utah.edu/~u0553130/MS/vertprofile/303/KSLC/KSLC_Jun18_0000.png)

***
**cross_section_wrfout.py** Plots a cross section of from the wrfout file. You need to know the grid location of where you want the cross section at.
![cross section location](http://home.chpc.utah.edu/~u0553130/MS/crosssection/Xsection.png)
![cross section](http://home.chpc.utah.edu/~u0553130/MS/crosssection/2015Jun18-0800.png)
***

***
**landuse_colormap.py** Sets colormap for various landuse categories used in WRF. Below is and example of MODIS landuse color scheme used.
![](http://home.chpc.utah.edu/~u0553130/Brian_Blaylock/images/lanuse_changes_and_Sat.png)
***

**plot_model_levs.py** Plots the model levels over a cross section of your domain
![](http://home.chpc.utah.edu/~u0553130/MS/ModelLevels/30.png)

***



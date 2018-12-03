Example of running gdal_retile_multi_N_p<br>
The workflow is:<br>
1. Using the supplied python script (**create_gdal_retile_multi_files.py**) create as many **gdal_retile_multi** files as you need.<br>

2. Place files in the same directory where your installation of GDAL has placed gdal_retile. Run each in its own command window like in the example image below (16 separate gdal_retile_multi scripts are being ran against 1 large virtual raster).<br><br>

<a href="https://github.com/cm0001/gdal_retile_multi/wiki/2-running-gdal_retile_multi"><img src="https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/running_gdal_retile_multi_n_n.png" align="left" height="700" width="1500" ></a>

<br><br>
As each level is completed, fewer and fewer processes are needed and they just drop out until the last level is completed by the single remaining 'gdal_retile_multi_N_p' process.

Once the imagepyramid tiles have been created you are ready to optionally tile cache them further and serve them via web services provided by software like [Geoserver](http://geoserver.org/)/[GeoWebCache](https://www.geowebcache.org/).
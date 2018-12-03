Example of running gdal_retile_multi_N_p<br>
The workflow is:<br>
1. Using the supplied python script (**create_gdal_retile_multi_files.py**) create as many **gdal_retile_multi** files as you need.<br><br><br>
Keep the number of computers used, their architecture and workload in mind. For example, I have access to several Win7x64 Enterprise SP1 (Intel(R) Core(TM) i7-4790 CPU@3.60 GHz pcs each with 16 GB of RAM. They can run eight (8) gdal_retile_multi processes easily if nothing else is running on them. An AMD Ryzen Threadripper 1950X 16-core @3.4GHz with 32GB of RAM running Win10x64 can easily run sixteen (16) and probably several more gdal_retile_multi processes.
<br><br>

2. Place files in the same directory where your installation of GDAL has placed gdal_retile. If multiple computers/servers are used, repeat this process for all machines involved. Run each **gdal_retile_multi** script in its own command window like the example below (16 separate gdal_retile_multi scripts are being ran against 1 large virtual raster).<br><br>
(**NOTE:** Avoid mistakenly running copies of the same gdal_retile_multi process. For example do not run two gdal_retile_multi_16_1.py's on the same dataset or your pyramid tiles may double in size/be corrupted due to overwriting. This is the reason for the file naming convention.)<br><br>

<img src="https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/running_gdal_retile_multi.png" width="1490" height="710">


![running gdal_retile_multi](https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/running_gdal_retile_multi.png)

<br><br>
As each level is completed, fewer and fewer processes are needed and they just drop out until the last level is completed by the single remaining 'gdal_retile_multi_N_p' process.

Once the imagepyramid tiles have been created you are ready to optionally tile cache them further and serve them via web services provided by software like [Geoserver](http://geoserver.org/)/[GeoWebCache](https://www.geowebcache.org/).
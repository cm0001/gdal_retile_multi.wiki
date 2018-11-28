Example of running gdal_retile_multi_N_p<br>
The workflow is:<br>
1. copy & rename gdal_retile_multi_N_p.py as many times as you want/need.<br>
   I like to rename the files in the format gdal_retile_multi_(total processes/files)_(this file's process).py<br><br>
2. edit variables "totalProcs" and "thisProc" in each file (they both occur twice at the bottom of the gdal_retile_multi_N_p.py code). Set these variables to the total number of gdal_retile_multi files used<br>
   totalProc = total number of processes (ex. 16) and<br>
   thisProc = the current file's process number (ex. 1, 2, 3...16)<br><br>
Ex.<br>Using 16 gdal_retile_multi files you would make 16 copies of the file and edit each file setting "totalProcs=16" and "thisProc=1,2,3...16" and for clarity you would probably want to rename each file to something like gdal_retile_multi_16_1.py, gdal_retile_multi_16_2.py ...etc.<br><br>
3. Place files in the same directory where your installation of GDAL has placed gdal_retile. Run each in its own command window like in the image below<br><br>

![running_gdal_retile_multi_N_p](https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/running_gdal_retile_multi_n_n.png)
<br><br>
As each level is completed, fewer and fewer processes are needed and they just drop out until the last level is completed by the single remaining 'gdal_retile_multi_N_p' process.

Once the imagepyramid tiles have been created you are ready to optionally tile cache them further and serve them via web services provided by software like [Geoserver](http://geoserver.org/)/[GeoWebCache](https://www.geowebcache.org/).
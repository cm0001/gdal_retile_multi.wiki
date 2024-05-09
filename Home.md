**_gdal_retile_multi_** processes work concurrently to **_divide-and-conquer_** the task of publishing a large raster image or set of images as an ImagePyramid.
<br><br>
The goal of using separate **_gdal_retile_multi_** processes is to minimize ImagePyramid creation time (maximize cpu).
<br><br>
![gdal_retile_multi_n_n](https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/gdal_retile_multi_n_n.png)
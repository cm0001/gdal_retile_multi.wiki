**_gdal_retile_multi_** processes work concurrently to **_divide-and-conquer_** the task of publishing a large raster image or set of images as an ImagePyramid. The idea is analogous to cutting the grass of a football field using ten (or any number N) lawnmowers - gdal_retile_multi - instead of using only one lawnmower as with gdal_retile.
<br><br>
The idea/goal of using separate **_gdal_retile_multi_** files is to minimize ImagePyramid creation time and maximize pc/server processing capacity.
<br><br>
![gdal_retile_multi_n_n](https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/gdal_retile_multi_n_n.png)
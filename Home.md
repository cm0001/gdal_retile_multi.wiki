**_'gdal_retile_multi'_** processes work concurrently to **_'divide-and-conquer'_** the task of publishing a large raster image or set of images as an ImagePyramid. The idea is analogous to cutting the grass of a football field using ten (or any number N) lawnmowers - gdal_retile_multi - instead of using only one lawnmower as with gdal_retile.
<br><br>
The idea of using separate 'gdal_retile_multi' files is an attempt to assure all available pc/server processing power is utilized and ImagePyramid creation time reduced.
<br><br>
![gdal_retile_multi_n_n](https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/gdal_retile_multi_n_n.png)
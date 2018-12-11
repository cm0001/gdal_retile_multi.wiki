Expanding on the great work of Christian Mueller (also Chris Giesey & Elijah Robison) called **_gdal_retile_**<br><br>
This code modification to **_gdal_retile_** allows multiple **_gdal_retile_multi_** processes to work concurrently in tiling one raster dataset 
for publishing as a ImagePyramid layer.
<br><br>
The goal is to **_reduce the time required to ImagePyramid large raster datasets_** by allowing multiple gdal_retile_multi processes to **_divide-and-conquer_** the task.
<br><br>
This process is **_interruptible_**, **_resumable_**, and **_can be ran on one pc/server or distributed across as many machines as you like_**.
<br><br>
![gdal_retile_multi_n_n](https://github.com/cm0001/gdal_retile_multi/blob/master/blob/master/img/gdal_retile_multi_n_n.png)
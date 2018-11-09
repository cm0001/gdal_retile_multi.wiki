I am not a programmer so this code - although perfectly functional - could use help.<br>

The current limitation is: the files must be run once to create the base pyramid layer (level = 0) like so:<br>

**gdal_retile_multi_16_1**.py -v -r bilinear **-levels 1** -useDirForEachRow -ps 2048 2048 -co "TILED=YES"  -co "BLOCKXSIZE=512" -co "BLOCKYSIZE=512"  -targetDir \\\\somedir \\\\someraster<br><br>
**gdal_retile_multi_16_2**.py -v -r bilinear **-levels 1** -useDirForEachRow -ps 2048 2048 -co "TILED=YES"  -co "BLOCKXSIZE=512" -co "BLOCKYSIZE=512"  -targetDir \\\\somedir \\\\someraster<br><br>
... more copies ...<br><br>
**gdal_retile_multi_16_16**.py -v -r bilinear **-levels 1** -useDirForEachRow -ps 2048 2048 -co "TILED=YES"  -co "BLOCKXSIZE=512" -co "BLOCKYSIZE=512"  -targetDir \\\\somedir \\\\someraster<br><br>

Then delete level 1 and keep only level 0.

Then re-run gdal_retile_multi to establish all other pyramid levels (levels > 0) like below:<br>

**gdal_retile_multi_16_1**.py -v -r bilinear **–pyramidOnly -s_srs EPSG:XXXX -levels 8** -useDirForEachRow -ps 2048 2048 -co "TILED=YES"  -co "BLOCKXSIZE=512" -co "BLOCKYSIZE=512"  -targetDir \\\\somedir \\\\someraster<br><br>
**gdal_retile_multi_16_2**.py -v -r bilinear **–pyramidOnly -s_srs EPSG:XXXX -levels 8** -useDirForEachRow -ps 2048 2048 -co "TILED=YES"  -co "BLOCKXSIZE=512" -co "BLOCKYSIZE=512"  -targetDir \\\\somedir \\\\someraster<br><br>
... more copies ...<br><br>
**gdal_retile_multi_16_16**.py -v -r bilinear **–pyramidOnly -s_srs EPSG:XXXX -levels 8** -useDirForEachRow -ps 2048 2048 -co "TILED=YES"  -co "BLOCKXSIZE=512" -co "BLOCKYSIZE=512"  -targetDir \\\\somedir \\\\someraster<br><br>

I think with some help, the code could be edited to allow use like the classic gdal_retile.py 
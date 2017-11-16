This is a quick guide on how to use point cloud (.las) files with QGIS.

First you need to find your data. In my case I found it from the national map:


### LASTools

These are a set of tools you'll need to visualise point clouds.

Download the tools from here:

https://rapidlasso.com/lastools/

Go into:

Processing >> Options >> Providers >> Tools for Lidar Data >> activate

You can set your folder to the QGIS Tools folder. may give you an MSYS folder error, but that just means you need to blank out the grass default msys folder then it will go away.

see [HERE](https://gis.stackexchange.com/questions/191590/qgis-2-14-1-lastools-install-error-wrong-value-for-parameter-msys-folder) for more details
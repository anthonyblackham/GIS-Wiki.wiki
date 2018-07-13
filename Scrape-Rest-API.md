There are a lot of GIS services online that have public REST endpoints, this data can be scraped if you need a local copy of the data to do more detailed analysis

*obligatory check legal standing of data before use etc. etc.

### Basic Overview

A simple manual method for loading data:

- assumes objects are queryable and return a geometry
- assumes 1000 feature limit

Rest API's follow this format:

serviceURL = "http://website.com/rest/services"

serviceMap = "/layers/MapServer/"

serviceLayerID = "0"

serviceMaxRequest = 1000

A real example would be something like:

`http://mtbachelor.co.washington.or.us/arcgiswa2/rest/services/LUT_ECS/Web_taxlots/MapServer/0`

You can get a list of object ID's with:

`query?where=1%3D1&returnIdsOnly=true&f=pjson`

eg: 

```
http://mtbachelor.co.washington.or.us/arcgiswa2/rest/services/LUT_ECS/Web_taxlots/MapServer/0/query?where=1%3D1&returnIdsOnly=true&f=pjson
```

If you want to scrape a web service and it has a limit a "simple" method is to generate a list of all object ID's, cut into chunks of 1000, query those chunks of 1000, then mash results together.

This is an example of one of those 1000 chunks generating a geojson: 

```
http://mtbachelor.co.washington.or.us/arcgiswa2/rest/services/LUT_ECS/Web_taxlots/MapServer/0/query?where=CID%3E%3D11753000+AND+CID%3C%3D11754000&text=&objectIds=&time=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&relationParam=&outFields=&returnGeometry=true&returnTrueCurves=false&maxAllowableOffset=&geometryPrecision=&outSR=&returnIdsOnly=false&returnCountOnly=false&orderByFields=&groupByFieldsForStatistics=&outStatistics=&returnZ=false&returnM=false&gdbVersion=&returnDistinctValues=false&resultOffset=&resultRecordCount=&f=geojson
```

### Tools/Scripts

There are a myriad of tools/scripts people have come up with.

[https://github.com/crackernutter/EsriRESTScraper](https://github.com/crackernutter/EsriRESTScraper)
see also: https://community.esri.com/thread/118781


### Install ijson dependency

copy the source files from [HERE](https://pypi.python.org/pypi/ijson)

and extract here:
```
C:\Python27\ArcGIS10.2
```

```
############################ Incomplete Attempts ##########################
### Install dependencies

Since we are working with python a windows machine through arcmap (and often people have work machines that are locked down) we'll try and get things running with what we have.

### Setup Tools

You first need a way to install a package manager

Download the source [setuptools](https://pypi.python.org/pypi/setuptools) to where python is installed eg

```
C:\Python27\ArcGIS10.2
```

from a command prompt:

```
cd c:/path/to/setuptools
python setup.py install
```

now that you have proper tools you can install pip and subsequently other packages/dependencies

#### Installing Pip (python package manager)

to avoid SSL issues use pip==1.2.1 

```
C:\Python27\ArcGIS10.2\Scripts\easy_install.exe pip 
```

### Install ijson dependency

```
pip install ijson
```
```



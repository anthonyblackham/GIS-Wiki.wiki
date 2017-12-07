There are a lot of GIS services online that have public REST endpoints, this data can be scraped if you need a local copy of the data to do more detailed analysis

*obligatory check legal standing of data before use etc. etc.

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



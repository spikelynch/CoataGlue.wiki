CoataGlue is designed to take metadata from a variety of different sources.  A data source is typically equipment or software which produces datasets in a common format.  Each data source has the following:

* a unique name (a string with no spaces)
* a converter class: this is a CoataGlue::Converter, which scans each data package and returns metadata and a list of payload files
* a crosswalk config file, which maps the metadata from the converter into the CoataGlue standard metadata format
* optionally, one or more templates, which can be used to do fancier conversions from native metadata formats into the standard format

Note that many different sources can use the same converter, and different sources can use the same set of templates.

## Source config file

Each data source has a section in this config file. All 

* **converter** - the CoataGlue::Converter class to use
* **ids** - the CoataGlue::ID class to use (currently, has to be CoataGlue::ID::NaiveSequence)
* **templates** - the templates directory to use



* **basedir** - the directory where data packages will be placed by the source

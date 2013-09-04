CoataGlue is designed to take metadata from a variety of different sources.  A data source is typically equipment or software which produces datasets in a common format.  Each data source has the following:

* a unique name (a string with no spaces)
* a converter class: this is a CoataGlue::Converter, which scans each data package and returns metadata and a list of payload files
* a crosswalk config file, which maps the metadata from the converter into the CoataGlue standard metadata format
* optionally, one or more templates, which can be used to do fancier conversions from native metadata formats into the standard format

Note that different sources can use the same converter, and different sources can use the same set of templates.

## Source config file

Each data source must have a section in this config file. The source's name is used as the header. All converter classes require the three config values **converter**, **ids** and **templates**:

* **converter** - the CoataGlue::Converter class to use
* **ids** - the CoataGlue::ID class to use (currently only CoataGlue::ID::NaiveSequence)
* **templates** - the directory containing the crosswalk config file and any templates

The CoataGlue::ID class generates unique IDs for this source.  There's only one of these so far, CoataGlue::ID::NaiveSequence - future releases may include ID generators which can handle multiple processes working on the one source.

In addition to the three compulsory values, each Converter class has its own config values.

### CoataGlue::Converter::FolderCSV

Each dataset arrives as a directory containing a CSV file with metadata and one or more data files. FolderCSV sources need the following extra config values:

* **basedir** - the directory in which the datasets will be written by the data capture source
* **datadir** - a regular expression: only directories matching this pattern will be converted
* **metadatafile** - a regular expression to match the metadata CSV file

### CoataGlue::Converter::XML

Each dataset arrives as an XML document, whose second-level elements are parsed as metadata fields.  One tag must be specified as containing the paths to one or more payload files.

* **basedir** - the directory in which the XML files will be written by the data capture source
* **metadatafile** - a regular expression to match the metadata files
* **datastreams** - elements with this tag will be interpreted as paths to the payload files.

## Example Data Source config file


    [Microscopes]
    converter:    CoataGlue::Converter::FolderCSV
    ids:          CoataGlue::ID::NaiveSequence
    templates:    Microscopes
    basedir:      /imports/scopes/
    metadatafile: ^metadata\.csv
    
    [Labshare]
    converter:    CoataGlue::Converter::XML
    ids:          CoataGlue::ID::NaiveSequence
    templates:    Labshare
    basedir:      /imports/labshare/
    metadatafile: ^.*\.xml
    datastreams:  location


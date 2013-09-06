**[Deployment Guide](./Deployment-Guide) / Prev: [Global Configuration](./Global-Configuration) | Next: [Fedora Integration](./Fedora-Integration)**
***

CoataGlue is designed to take metadata from a variety of different sources.  A data source is typically equipment or software which produces datasets in a common format.  Each data source has the following:

* a unique name (a string with no spaces)
* a converter class: this is a CoataGlue::Converter, which scans each data package and returns metadata and a list of payload files
* a crosswalk config file, which maps the metadata from the converter into the CoataGlue standard metadata format
* optionally, one or more templates, which can be used to do fancier conversions from native metadata formats into the standard format

Note that different sources can use the same converter, and different sources can use the same set of templates.

## Source config file

A global config file, usually called DataSources.cf, which has a section for each data source. The source's name is used as the header. All sources must have three config values **converter**, **ids** and **templates**:

* **converter** - the CoataGlue::Converter class to usei
* **ids** - the CoataGlue::ID class to use (currently only CoataGlue::ID::NaiveSequence)
* **templates** - the directory containing the crosswalk config file and any templates

The CoataGlue::ID class generates unique IDs for this source.  There's only one of these so far, CoataGlue::ID::NaiveSequence - future releases may include ID generators which can handle multiple processes working on the one source.

In addition to the three compulsory values, each Converter class has its own config values.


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

## Crosswalk config files and templates

CoataGlue has a single Templates directory (configured by the COATAGLUE_TEMPLATES environment variable) which contains a DATASOURCE.cf crosswalk file for each data source and one ore more directories containing templates for doing more complicated data conversions.  Here's an example of a crosswalk file.

    [metadata]
    title:          title
    project: 	    activity
    group:          group
    creator: 	    creator
    supervisor:     supervisor
    datecreated:    collectiondate
    description:    description
    service:	    service
    access:         access
    share:          share
    datastreams:    location

Each crosswalk file must have a section named "metadata", which maps the source's metadata fields (on the right-hand side) to standard metadata fields (on the left-hand side).

### Templates

If the right-hand value in a metadata mapping ends with '.tt', it is interpreted as a template filename.  Templates should be placed in the directory defined by COATAGLUE_TEMPLATES. 

The templates are processed using the Perl [Template Toolkit](http://www.template-toolkit.org/). Each template can access all of the source's native metadata fields.  Examples of some templates can be seen in the [test fixtures](/spikelynch/CoataGlue/tree/master/src/t/Fixtures/Config/Templates).

### Crosswalk handlers

Handlers are keywords which can do common data operations without the need for a template.

**date DATEPATTERN YEAR MON DAY [HOUR] [MIN] [SEC]**

Parses dates and/or times. DATEPATTERN is a regular expression which matches date components. It should be followed by the keywords YEAR, MON, DAY, and optionally HOUR, MIN and SEC, in the order in which they are matched by DATEPATTERN.

For example, this date handler will parse dates in the format "2013-10-31"

    datecreated collectiondate date (\d+)-(\d+)-(\d+) YEAR MON DAY

A date handler needs to have YEAR, MON and DAY: the time keywords HOUR, MIN and SEC are optional

**map MAPNAME**

The map handler lets you define a value mapping for the crosswalk field. This can be useful if a data capture app uses different terminology than CoataGlue.  The value mapping is defined as another section in the config file and referred to by its heading.  For example, this handler maps the access value 'open access' to 'public', 'uts' to 'uts' etc.

    [metadata]
    access access map _mapaccess
    
    [_mapaccess]
    open access:    public
    uts:            uts
    closed:         closed

**timestamp**

This handler appends a timestamp to the end of the field.  It's for testing: when creating dozens of ReDBox records from the same five fixture records, it's good to have a way to tell them apart.

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Global Configuration](./Global-Configuration) | Next: [Fedora Integration](./Fedora-Integration)**
![CoataGlue system diagram](https://raw.github.com/spikelynch/CoataGlue/master/doc/images/CoataGlue.png)

The core of CoataGlue is a set of Perl classes and a command line harvest script. It takes datasets with metadata records from a variety of sources and does the following:

* Scans a set of data sources, reads the metadata and crosswalks it into a standard common metadata format;
* Writes out metadata records to a ReDBox alerts directory to be ingested into the Research Data Catalogue;
* Copies the payload files to a directory for web publishing;
* Creates a digital object for the dataset in Fedora Commons and adds the payloads as datastreams.

CoataGlue also includes Damyata, a Dancer web app which uses the access rights metadata in ReDBox to control access to datasets and generates landing pages for datasets with links to the datastream payloads.

The current version works with the three DC18 data capture applications and the UTS ReDBox/Mint research data catalogue. The software has been designed to be extensible to more data capture formats (using a plugin model) and talks to the Fedora Commons repository using the Catmandu API.
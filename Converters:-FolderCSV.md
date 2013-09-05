### CoataGlue::Converter::FolderCSV

Each dataset arrives as a directory containing a CSV file with metadata and one or more data files. FolderCSV sources need the following extra config values:

* **basedir** - the directory in which the datasets will be written by the data capture source
* **datadir** - a regular expression: only directories matching this pattern will be converted
* **metadatafile** - a regular expression to match the metadata CSV file

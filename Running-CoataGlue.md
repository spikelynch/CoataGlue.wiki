**[Deployment Guide](./Deployment-Guide) / Prev: [Unit Tests](./Unit-Tests)**
***
Assuming all of the configuration and testing has beeen done, you can now start to run harvests

## CoataGlue harvest script

The harvest script is /src/coataglue.pl.  This script does the following:

* Read the data sources from DataSources.cf
* Load a history file for each source from the store directory (which is configured in CoataGlue.cf as **General.store**). If no history file exists for a source it's given an empty history
* For each data source:
    * Scan the source and get a list of datasets
    * Remove all the datasets which the script has already converted (by comparing against the history)
    * For each of the new datasets:
        * Crosswalk the dataset's metadata and payload files to a CoataGlue::Dataset object
        * Add the dataset's payload files to the Fedora repository: this gives the dataset a Fedora ID, which is used to build a dataset URL - this is the landing page URL for the dataset.
        * Set the CoataGlue::Datasets's repositoryURL value to the landing page URL
        * Create a handle for the dataset and write out a batch file which can be used to add the handle to our handle server. The batch file contains the repositoryURL, which is where it will redirect.
        * Write an XML file to the ReDBox alerts directory
        * Set the dataset's status in the history to 'ingested'
    * Once all of the new datasets have been processed, the history for this source is written back to the store directory.




***
**[Deployment Guide](./Deployment-Guide) / Prev: [Unit Tests](./Unit-Tests)**

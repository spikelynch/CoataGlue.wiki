**[Deployment Guide](./Deployment-Guide) / Prev: [Unit Tests](./Unit-Tests)**
***
Assuming all of the configuration and testing has beeen done, you can now start to run harvests.

## The harvest cycle

The harvest script is /src/coataglue.pl.  This script does the following:

* Read the data sources from DataSources.cf
* Load a history file for each source from the store directory (which is configured in CoataGlue.cf as **General.store**). If no history file exists for a source it's given an empty history
* For each data source:
    * Scan the source and get a list of datasets
    * Remove all the datasets which the script has already converted (by comparing against the history)
    * For each of the new datasets:
        * Crosswalk the dataset's metadata and payload files to a CoataGlue::Dataset object
        * Assign the dataset an ID number for this source.  The source name and the ID together make the dataset's "global id", like "MIF1" or "Labshare30".  IDs are just a sequence created by finding the highest ID in the source's history and adding one.
        * Add the dataset's payload files to the Fedora repository: this gives the dataset a Fedora ID, which is used to build a dataset URL - this is the landing page URL for the dataset.
        * Set the CoataGlue::Datasets's repositoryURL value to the landing page URL
        * Create a handle for the dataset and write out a batch file which can be used to add the handle to our handle server. The batch file contains the repositoryURL, which is where it will redirect.
        * Write an XML file to the ReDBox alerts directory
        * Set the dataset's status in the history to 'ingested'
    * Once all of the new datasets have been processed, the history for this source is written back to the store directory.

## Harvest script options

The harvest script is still a bit annoying and fiddly: apologies.  Here are its command line options:

* -t Run in test mode - writes out the datasets to the test directory (configured as Redbox.testdirectory), doesn't record anything in the history
* -g Run for real - write datasets to Redbox.directory and record that they've been scanned in the history
* -l -s SOURCE - Dumps out the history for SOURCE, including the metadata file, id # and status for each dataset
* -l - Dumps out the history for all sources
* -s SOURCE - Only scan for a single source.  Can be used with -t or -g
* -s SOURCE -d ID - Scan a single dataset.  Will process the dataset whether or not it's in the history. Needs -s SOURCE as well.

The stuff for rescanning datasets is still a bit half-baked, because if ReDBox sees a particular XML file and processes it, it will never process a file with the same name again.  If you re-harvest say "MIF3" with coataglue.pl -s MIF -d 3, coataglue will write out MIF.3.xml to the ReDBox alerts directory, and if ReDBox has already harvested it it will ignore it.

In practice, while testing, I've delete the particular source's history file, rerun coataglue and then renamed the xml file to give it a new name.  What should happen is that the ID for the dataset should still be incremented when it's reharvested so that the ReDBox file is new.

## Harvest script environments

coataglue needs a bunch of environment variables set so that it knows the locations of the CoataGlue code, the config files and the logging configuration.  In the /src directory there are a couple of bash scripts to help:

* harvest.sh - this sets all the environment variables and runs coataglue.pl -g (harvest everything)
* harvest_test.sh - same as harvest.sh but runs coataglue.pl -t (test harvest everything)
* cg_env.sh - this just sets the environment variables - handy for running in your shell so that you can then run coataglue.pl directly.

## Logging

CoataGlue uses Log::Log4perl - this is highly configurable via the log4j.properties file - see the harvest and cg_env scripts for its location.

Here are the logging levels the CoataGlue code uses:

* TRACE - insane amounts of detail
* DEBUG - less than TRACE but still too much for production work
* INFO - will log significant events like ingesting a dataset.  Probably where we want it for production.
* WARN - warns of data integrity problems, mostly
* ERROR - anything that stops an essential stage of the cycle for a dataset is an ERROR.

You can set the logging levels differently for different CoataGlue modules. The general rule is that a class's logger is its full name with "." instead of "::".  These are the most useful loggers for debugging harvest problems

    CoataGlue::Source                  => log4j.logger.CoataGlue.Source
    CoataGlue::Dataset                 => log4j.logger.CoataGlue.Dataset
    CoataGlue::Datastream              => log4j.logger.CoataGlue.Datastream
    CoataGlue::Converter::XML          => log4j.logger.CoataGlue.Converter.XML
    CoataGlue::Converter::FolderCSV    => log4j.logger.CoataGlue.Converter.XML
    coataglue.pl                       => log4j.logger.CoataGlue.coataglue_pl

Log4perl allows us to trigger email notifications for certain logging levels - we'll probably use this on WARN and ERROR once it's up and running automatically.

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Unit Tests](./Unit-Tests)**
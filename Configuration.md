## Global configuration

The global configuration file contains settings which apply to all CoataGlue data sources. It's in Config::Std format.

### General

* timeformat - stftime format string for all timestamps
* store - a writable directory where CoataGlue keeps track of which datasets it has seen and converted

### Publish

Settings for publishing datasets on the web. See [Damyata Deployment](./Damyata-Deployment) for a detailed explanation of how publishing works and exactly how these settings are used.

* datastreams - 'urls' or 'files'. Controls how payloads are sent to Fedora Commons
* directory - the root directory where datasets are copied to be published on the web. It should contain subdirectories corresponding to different audiences ('public', 'UTS', etc) with appropriate access controls
* datastreamurl - the base URL of datastreams
* dataseturl - the base URL of datasets

### RepositoryCrosswalk

This is a list of key-value pairs which are used to convert the [standard CoataGlue metadata](./Metadata)  fieldss for a dataset (on the right) to the Dublin Core values expected by the Fedora repository (on the left)

* title: title
* description: description
* creator: creator
* date: datecreated
* identifier: id
* source: service

### PersonCrosswalk

A list of key-value pairs which are used to crosswalk the return values from the Solr name authority (on the right) to the field names in CoataGlue::Person objects (on the left)

givenname: Given_Name
familyname: Family_Name
honorific: Honorific
jobtitle: Job_Title
groupid: GroupID_1

### Redbox

Settings for writing out metadata records which ReDBox will ingest using the new-alerts system.
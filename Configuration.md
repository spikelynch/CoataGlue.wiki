## Global configuration

### General

* timeformat - stftime format string for all timestamps

### Store

* store - a writable directory where CoataGlue keeps a history file for each datasource

### Publish

See [Damyata Deployment](./Damyata-Deployment) for a detailed explanation of how publishing works and exactly how these settings are used. on what this section means.

* datastreams - 'urls' or 'files'. Controls how payloads are sent to Fedora Commons
* directory - the root directory where datasets are copied to be published on the web. It should contain subdirectories corresponding to different audiences ('public', 'UTS', etc) with appropriate access controls
* datastreamurl - the base URL of datastreams
* dataseturl - the base URL of datasets

### RepositoryCrosswalk

* title
* description
* creator
* date
* identifier
* source
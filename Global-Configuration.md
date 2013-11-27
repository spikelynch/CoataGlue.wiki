**[Deployment Guide](./Deployment-Guide) / Prev: [Perl Dependencies](./Perl-Dependencies) | Next: [Data Source Configuration](./Data-Source-Configuration)**
***

## Environment variables

The harvest.pl script needs the following information via environment variables:

<table>
<tr><th>Variable</th><th>Description</th></tr>
<tr><td>COATAGLUE_HOME</td>        <td>The root directory of the CoataGlue install</td></tr>
<tr><td>COATAGLUE_PERLLIB</td>     <td>Location of the Perl classes (src/lib in the distribution)</td></tr>
<tr><td>COATAGLUE_LOG4J</td>       <td>The Log::Log4perl config file</td></tr>
<tr><td>COATAGLUE_CONFIG</td>      <td>The global configuration file</td></tr>
<tr><td>COATAGLUE_SOURCES</td>     <td>The data sources configuration file</td></tr>
<tr><td>COATAGLUE_TEMPLATES</td>   <td>The templates directory</td></tr>
</table>

CoataGlue logs using the Log::Log4perl framework.  The config file tells the logger which file to log to and allows you to control logging levels for individual classes and test scripts.  See [log4j.properties](/spikelynch/CoataGlue/blob/master/src/log4j.properties) as an example.

## GLobal configuration

The global configuration file (set by the environment variable COATAGLUE_CONFIG) contains settings which apply to all CoataGlue data sources. It's in Config::Std format.  A sample is included in the [test fixtures](/spikelynch/CoataGlue/blob/master/src/t/Fixtures/Config/SampleCoataGlue.cf)

When the config file is parsed, $COATAGLUE will be expanded to the value in the environment variable $COATAGLUE_HOME.

### General

* **timeformat** - stftime format string for all timestamps
* **store** - a writable directory where CoataGlue keeps track of which datasets it has senen and converted
* **handles** - your Handle prefix ("http://hdl.handle.net/$YOURCODE/")

### Repository

Settings for the Fedora Commons repository. See [Fedora Integration](./Fedora Integration) and [Damyata Deployment](./Damyata-Deployment) for details about how the Fedora repository is used with Damyata to host datasets on the web.

* **baseurl** - Location of the Fedora repository
* **username** - Fedora admin username
* **password** - Fedora admin password
* **model** - A Catmandu data model for storing metadata in the repository

### Publish

Settings for publishing datasets on the web. See [Damyata Deployment](./Damyata-Deployment) for a detailed explanation of how publishing works and exactly how these settings are used.

* **datastreams** - 'urls' or 'files'. Controls how payloads are sent to Fedora Commons
* **directory** - the root directory where datasets are copied to be published on the web. It should contain subdirectories corresponding to publication targets such as 'public', 'UTS', etc.
* **targets** - a space-delimited list of the publication targets n
* **datastreamurl** - the base URL of datastreams
* **dataseturl** - the base URL of datasets

### RepositoryCrosswalk

This is a list of key-value pairs which are used to convert the [standard CoataGlue metadata](./Standard-Metadata) fields for a dataset (on the right) to the Dublin Core values expected by the Fedora repository (on the left)

* **title**: title) with appropriate access control
* **description**: description) with appropriate access control
* **creator**: creator
* **date**: datecreated
* **identifier**: id
* **source**: service

### PersonCrosswalk

A list of key-value pairs which are used to crosswalk the return values from the Solr name authority (on the right) to the field names in CoataGlue::Person objects (on the left)

* **givenname**: Given_Name
* **familyname**: Family_Name
* **honorific**: Honorific
* **jobtitle**: Job_Title
* **groupid**: GroupID_1

### Redbox

Settings for integrating with ReDBox. See the [ReDBox integration](./ReDBox-Integration) page for more details.

* **directory**: ReDBox alerts directory. CoataGlue will write standard metadata in XML to this location.
* **testdirectory**: Used for testing ReDBox output without actually ingesting.
* **extension**: The file extension for XML files.  Must correspond to the ReDBox alerts configuration.
* **staffhandle**: Prefix for building staff handles.
* **datasethandle**: Prefix for building dataset handles
* **handlerequest**: Template file for creating handle request files
* **cryptkey**: The secret key for encrypting staff IDs. A 20-digit hexadecimal number.
* **jsonmap**: The ReDBox alerts XML map file for crosswalking standard metadata into ReDBox's internal fields

### Mint

* **solr**: The url on the Mint server for running Solr searches.
* **core**: The name of the Solr core for Mint lookups 

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Perl Dependencies](./Perl-Dependencies) | Next: [Data Source Configuration](./Data-Source-Configuration)**
**[Deployment Guide](./Deployment-Guide) / Prev: [Data Source Configuration](./Data-Source-Configuration) | Next: [Fedora Integration](./Fedora-Integration)**
***

The way the CoataGlue system handles web hosting is a little complicated: here's a breakdown.

**Dataset landing pages** are served by Damyata, a small web app written in the Dancer framework. Damyata processes web requests as follows:

* Take a request URL like http://data.institution.edu.au/dataset/FEDORAID and looks it up in ReDBox via a Solr query.
* If a ReDBox record is found, and its Access Rights field indicates that it's public, Damyata looks up the Fedora ID in Fedora and gets the basic metadata and a list of datastream URLs, and returns a landing page.

The **datastreams** themselves are not hosted in Dancer, since they're static content which is likely to be quite large.  We're using [nginx](http://nginx.org/en/), but any decent web server could do the job. The payload section should be a directory with subdirectories matching target audiences: like 'public' or 'uts' or 'loval' etc.
The relevant section for configuring web hosting in the global config file is **Publish**:

* datastreams: this controls how the payloads will be passed into Fedora - either as files, or URLs. We've only done URLs. Value should be 'urls' or 'files'.
* directory: this is the root directory of the payload section on the static content web host.
* datastreamurl: this is the base URL of the static content web hosthttp://nginx.org/en/
* dataseturl: this is the base URL of the Damyata landing pages (in the example above, http://data.institution.edu.au/dataset)
* targets: this is a whitespace-delimited list of the publication target directories on the static content web host.

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Data Source Configuration](./Data-Source-Configuration) | Next: [Fedora Integration](./Fedora-Integration)**


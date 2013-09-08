**[Deployment Guide](./Deployment-Guide) / Prev: [Fedora Integration](./Fedora-Integration) | Next: [ReDBox Integration](./ReDBox Integration)**
***

## Overview

Damyata is the web app which generates landing pages for datasets.  It's written with the Perl web framework Dancer. The data payloads themselves are not served via Damyata (Dancer is not recommended for serving up large static files) but are hosted on a suitable web server - we are using nginx.

Damyata has the following jobs:

* Look up a dataset in ReDBOx (via a Solr search for the dataset URL) and check that its access rights setting allows it to be published
* Look up the corresponding digital object in Fedora to get the DC metadata and a list of datastreams (payloads)
* Build a landing page which has the metadata and links to the datastreams.

Dancer follows the [PSGI](http://plackperl.org/) standard for deploying web applications. There are plenty of different options for production deployment - you should get your sysadmin team to advise you on what's the best solution for your environment.

## Configuration

Damyata (like most Dancer apps) has its config split between the global config file (Damyata/config.yml) and the environment config files (Damyata/environments/development.yml and production.yml).  The important settings are as follows:

    # In config.yml
    
    # redbox_map converts the return values from Solr into Damyata's format.
    redbox_map:
      title:              dc:title
      description:        dc:description
      access:             dc:accessRights.skos:prefLabel
      created:            dc:created
      creator_title:      dc:creator.foaf:Person.1.foaf:title
      creator_familyname: dc:creator.foaf:Person.1.foaf:familyName
      creator_givenname:  dc:creator.foaf:Person.1.foaf:givenName
    
    # In development.yml and production.yml:

    # urls.datastreams is the base URL for the data files served statically
    # (ie a public example would be http://data.your.institution/public/7878.jpg)
    # datasetpath 
    urls:
      datastreams: http://data.your.institution
      datasetpath: dataset
    
    solr:
      server: http://localhost:9000/solr
      core:   fascinator
      search: bibo:Website.1.dc:identifier
  
    fedora:
      url:       http://localhost:8080/fedora
      user:      fedoraAdmin
      password:  ########


***
**[Deployment Guide](./Deployment-Guide) / Prev: [Fedora Integration](./Fedora-Integration) | Next: [ReDBox Integration](./ReDBox Integration)**
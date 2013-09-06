**[Deployment Guide](./Deployment-Guide) / Prev: [Data Source Configuration](./Data Source Configuration) | Next: [Damyata Deployment](./Damyata Deployment)**
***

[Fedora Commons](http://www.fedora-commons.org/) is a digital object repository which we are using to give a persistent internal ID to datasets and to associate these datasets with payloads ("datastreams", in Fedora's terminology).

When CoataGlue processes a dataset, it creates a Fedora object, adds Dublin Core metadata and each of the object's datastreams to the repository.  Damyata uses this to find the datastreams when it creates a landing page.  In future, we plan on using Fedora to store auxiliary data against datasets (discipline-specific metadata, thumbnails for large images or videos, graphic visualisations of datasets, etc)

The configuration fields required by CoataGlue to connect to the Fedora repository are configured in the [global config file](./Global-Configuration).

CoataGlue connects with Fedora using the [Catmandu API](http://search.cpan.org/~nics/Catmandu-0.0103/) which is part of the [LibreCat](http://librecat.org/) open library tools project.  In theory, it should be possible to get CoataGlue working with a different repository which also has a Catmandu::Store::XXX interface - this would be done by subclassing the CoataGlue::Repository object - but would require some development work.

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Data Source Configuration](./Data Source Configuration) | Next: [Damyata Deployment](./Damyata Deployment)**
**[Deployment Guide](./Deployment-Guide) / Prev: [Damyata Deployment](./Damyata-Deployment) | Next: [Unit Tests](./Unit-Tests)**
***

CoataGlue produces XML documents describing datasets which can be ingested by ReDBox using its **new-alerts** system.

    [Redbox]
    directory:      /export/ReDBox
    testdirectory:  $COATAGLUE/src/t/Test/ReDBox
    extension: 	    xml		
    staffhandle:    id
    datasethandle:  ds
    handlerequest:  handle_request.tt
    handledir:      $COATAGLUE/src/t/Test/Handles
    cryptkey:       ####################
    jsonmap:        Config/DCXMLmap.json


Redbox.directory is where the XML is written, and should be configured as a new-alerts feed in ReDBox.

Metadata files are written with the extension defined in Redbox.extension.

The cryptkey value is a 20-byte hex string used as a secret when encrypting staff ID for handles.

Staff handles look like this: http://hdl.handle.net/$INST/id$HASHEDID

Dataset handles look like this: http://hdl.handle.net/$INST/ds$HASHEDDATASET

Where $INST is the institutions handle ID.

When CoataGlue writes a dataset to ReDBox, it also creates a handle request file via the handlerequest template, and writes the file into handledir.  The handlerequest will point the dataset handle at the repository URL for the dataset.

ReDBox must be configured to read the alerts from the ingest directory.  This is outside the scope of this document, but some documentation can be found on the [ReDBox documentation website](http://www.redboxresearchdata.com.au/documentation/system-administration/administering-redbox/configuring-alerts).

A sample XML mapping file is available [here](https://github.com/spikelynch/CoataGlue/blob/master/src/t/Fixtures/ReDBox/Config/DCXMLmap.json).

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Damyata Deployment](./Damyata-Deployment) | Next: [Unit Tests](./Unit-Tests)**
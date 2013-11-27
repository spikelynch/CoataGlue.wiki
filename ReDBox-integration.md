**[Deployment Guide](./Deployment-Guide) / Prev: [Damyata Deployment](./Damyata-Deployment) | Next: [Unit Tests](./Unit-Tests)**
***

CoataGlue produces XML documents describing datasets which can be ingested by ReDBox using its **new-alerts** system.

    [Redbox]
    directory:      $COATAGLUE/src/t/Test/ReDBox
    #directory:       /opt/redbox/home/alerts/
    testdirectory:  $COATAGLUE/src/t/Test/ReDBox
    extension: 	    xml		
    staffhandle:    id
    datasethandle:  ds
    handlerequest:  handle_request.tt
    handledir:      $COATAGLUE/src/t/Test/Handles
    cryptkey:       1E23F1709478F63D2083
    jsonmap:        Config/DCXMLmap.json


***
**[Deployment Guide](./Deployment-Guide) / Prev: [Damyata Deployment](./Damyata-Deployment) | Next: [Unit Tests](./Unit-Tests)**
**[Deployment Guide](./Deployment-Guide) / Prev: [Perl Dependencies](./Perl-Dependencies) | Next: [Global Configuration](./Global-Configuration)**
***

**NOTE:** successfully running all of the test scripts requires test versions of the Fedora and Damyata servers, so if you really want to run all of these it's probably best to read the rest of this Deployment Guide first and then come back here.

If you just want to test the basics, 000_load.t, 001_init.t and 002_harvest.t can be run on their own and will check that the basic system components are in place.

For any tests to run, you must copy src/t/Fixtures/Config/SampleCoataGlue.conf to CoataGlue.conf and 



* 000_load.t                    
* 001_init.t                    
* 002_harvest.t                 
* 00301_converter_FolderCSV.t    
* 00302_converter_XML.t         
* 004_metadata_xml.t            
* 005_write_redbox.t            
* 006_fedora.t                  
* 007_publish.t.later.folks     
* 008_people.t                  
* 009_full_publish.t.later.folks
* 101_date_handler.t            
* 102_encrypt_staff_ids.t       
* 103_datastream_ids.t          
* 104_map_handler.t             
* 105_timestamp_handler.t       

You can run src/t/000_load.t to test whether all the Perl dependencies have been installed properly.

***


***
**[Deployment Guide](./Deployment-Guide) / Prev: [Perl Dependencies](./Perl-Dependencies) | Next: [Global Configuration](./Global-Configuration)**
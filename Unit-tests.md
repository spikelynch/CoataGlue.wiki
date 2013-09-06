**[Deployment Guide](./Deployment-Guide) / Prev: [Perl Dependencies](./Perl-Dependencies) | Next: [Global Configuration](./Global-Configuration)**
***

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

You'll need to set up a global config file in the test fixtures directory.  Go to src/t/Fixtures/Config and copy SampleCoataGlue.conf to CoataGlue.conf, and then edit the latter to point the various components at your test environment.

Once that's done, cd to  **prove** in src/ 

***
**[Deployment Guide](./Deployment-Guide) / Prev: [Perl Dependencies](./Perl-Dependencies) | Next: [Global Configuration](./Global-Configuration)**
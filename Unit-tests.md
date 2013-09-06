**[Deployment Guide](./Deployment-Guide) / Prev: [ReDBox Integration](./Redbox-Integration)**
***

**NOTE:** successfully running all of the test scripts requires test versions of the Fedora and Damyata servers and a Mint server to do researcher ID lookups, which is why this page is at the end.

If you just want to test the basics, 000_load.t, 001_init.t and 002_harvest.t can be run on their own and will check that the basic system components are in place.

For any tests after 000_load.t to run, you must copy src/t/Fixtures/Config/SampleCoataGlue.conf to CoataGlue.conf so that CoataGlue can read in its basic config.  The following lists which tests need what 

<table>
<tr><th>Script</th><th>CoataGlue.cf</th><th>Mint</th><th>Fedora</th><th>Damyata</th></tr>
<tr><td>000_load.t</td><td></td><td></td><td></td><td></td></tr>             
<tr><td>001_init.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>002_harvest.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>00301_converter_FolderCSV.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>00302_converter_XML.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>004_metadata_xml.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>005_write_redbox.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>006_fedora.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>008_people.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>101_date_handler.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>102_encrypt_staff_ids.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>103_datastream_ids.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>104_map_handler.t</td><td></td><td></td><td></td><td></td></tr>
<tr><td>105_timestamp_handler.t</td><td></td><td></td><td></td><td></td></tr>
</table>

***
**[Deployment Guide](./Deployment-Guide) / Prev: [ReDBox Integration](./Redbox-Integration)**
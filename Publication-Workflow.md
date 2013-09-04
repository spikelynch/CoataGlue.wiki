A step-by-step guide to the fairly complicated CoataGlue publication workflow

<table>
<tr><th>Stage</th><th>Description</th></tr>
<tr>
  <td><strong>Capture</strong></td>
  <td>A data package from one of the data sources is written into an ingest directory</td>
</tr>
<tr>
  <td><strong>Convert</strong></td>
  <td>A CoataGlue::Converter class reads the data package and crosswalks the metadata into 
      the <a href="Metadata">standard format</a></td>
</tr>
<tr>
  <td><strong>Fedora Object</strong></td>
  <td>A digital object is created in the Fedora repository and the standard metadata is crosswalked into DC and added to the object.  The dataset now has a Fedora PID.</td>
</tr>
<tr>
  <td><strong>Web</strong></td>
  <td>If the metadata's <strong>access</strong> value requires it to be published on the web, a directory is 
      created for it in the appropriate static web hosting directory.  Each of the dataset's datastreams will now
      have a URL like <strong>http://researchdata.your.institution/public/PID/DSID</strong>.  The DSID here is a Fedora datastream ID, which CoataGlue will create from the underlying filename (but may adjust in order to fit in with the constraints on allowable Fedora DSIDS).</td>
</tr>
<tr>
  <td><strong>Fedora Datastreams</strong></td>
  <td>Each of the datastream URLs is added to the Fedora object.</td>
</tr>
<tr>
  <td><strong>ReDBox</strong></td>
  <td>A landing page URL is created for the object, which includes the Fedora Commons PID (something like <strong>http://researchdata.your.institution/datasets/PID</strong>).  The landing page URL will point to wherever Damyata has been deployed.  An XML file with the metadata for this object, including the landing page URL, is written into the ReDBox alerts directory and ingested into ReDBox.</td>
</tr>
<tr>

  <td><strong>Review</strong></td>
  <td>The dataset now goes through the ReDBox metadata review cycle, and is eventually accepted for publication.</td>
</tr>
<tr>
  <td><strong>Publication</strong></td>
  <td>The dataset appears in the RIF-CS feed to ANDS/RDA, with the landing page URL.  When a browser hits the URL, Damyata looks up the record by doing a Solr search for the URL in ReDBox and confirms that the access rights value for the dataset is appropriate.  If it is, Damyata serves a landing page for the dataset, which includes the DC metadata from Fedora and a list of links to the payload datastreams on static hosting.</td>
</tr>
</table>

For information on how to set up the publication cycle, see [Damyata Deployment](./Damyata-Deployment)
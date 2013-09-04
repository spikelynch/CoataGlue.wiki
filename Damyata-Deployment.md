## Publication cycle

A step-by-step guide to the CoataGlue publication cycle, which is fairly complicated.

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
  <td><strong>Add to Fedora</strong></td>
  <td>A digital object is created in the Fedora repository and the standard metadata is crosswalked into DC and added to the object.  The dataset now has a Fedora PID.</td>
</tr>
<tr>
  <td><strong>Copy payloads</strong></td>
  <td>If the metadata's <strong>access</strong> value requires it to be published on the web, a directory is 
      created for it in the appropriate static web hosting directory.  Each of the dataset's datastreams will now
      have a URL like http://researchdata.your.institution/public/PID/DSID.  The DSID here is a Fedora datastream ID, which CoataGlue will create from the underlying filename (but may adjust in order to fit in with the constraints on allowable Fedora DSIDS).</td>
</tr>
<tr>
  <td><strong>Conversion</strong></td>
  <td>The appropriate CoataGlue::Converter class reads the data package and crosswalks the metadata into 
      the <a href="Metadata">standard format</a></td>
</tr>
<tr>
  <td><strong>Conversion</strong></td>
  <td>The appropriate CoataGlue::Converter class reads the data package and crosswalks the metadata into 
      the <a href="Metadata">standard format</a></td>
</tr>
<tr>
  <td><strong>Conversion</strong></td>
  <td>The appropriate CoataGlue::Converter class reads the data package and crosswalks the metadata into 
      the <a href="Metadata">standard format</a></td>
</tr>
<tr>
  <td><strong>Conversion</strong></td>
  <td>The appropriate CoataGlue::Converter class reads the data package and crosswalks the metadata into 
      the <a href="Metadata">standard format</a></td>
</tr>



</table>
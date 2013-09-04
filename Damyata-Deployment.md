## Publication cycle

A step-by-step guide to the CoataGlue publication cycle, which is fairly complicated.

<table>
<tr><th>Stage</th><th>Description</th></tr>
<tr>
  <td>Capture</td>
  <td>A data package from one of the data sources is written into an ingest directory</td>
</tr>
<tr>
  <td>Conversion</td>
  <td>The appropriate CoataGlue::Converter class reads the data package and crosswalks the metadata into 
      the [standard format](./Medata)</td>
</tr>
</table>
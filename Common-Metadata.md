Each CoataGlue::Dataset has the following metadata fields.

<table>
<tr><th>Field</th> <th>Description</th><th>Required</th></tr>
<tr><td>title</td><td>The dataset's title</td><td>Y</td></tr>
<tr><td>description</td><td>Description of the dataset</td><td>Y</td></tr>
<tr><td>activity</td><td>Associated activity (project name/number)</td><td>N</td></tr>
<tr><td>service</td><td>The service ID (if definedsource)</td><td>N</td></tr>
<tr><td>creator</td><td>The researcher who created the dataset</td><td>Y</td></tr>
<tr><td>supervisor</td><td>The researcher's supervisor (if they are an HDR student)</td><td>N</td></tr>
<tr><td>file</td><td>The source metadata file</td><td>Y</td></tr>
<tr><td>location</td><td>The location of the original data (a path to a directory, a URL, or a physical location description)</td><td>Y</td></tr>
<tr><td>source</td><td>The name of the data capture source</td><td>Y</td></tr>
<tr><td>id</td><td>An ID for this dataset, unique for this source</td><td>Y</td></tr>
<tr><td>globalid</td><td>A global ID (usually the source + the id)</td><td>Y</td></tr>
<tr><td>datecreated</td><td>When the data was created</td><td>Y</td></tr>
<tr><td>dateconverted</td><td>When the dataset's metadata was converted</td><td>Y</td></tr>
<tr><td>datastreams</td><td>A list of datastreams (file pathes)</td><td>N</td></tr>
<tr><td>access</td><td>A label specifying an access audience. For eg, 'public', 'UTS', etc</td><td>Y</td></tr>
<tr><td>spatial</td><td>The spatial coverage of the data</td><td>N</td></tr>
<tr><td>temporal</td><td>The temporal coverage of the data</td><td>N</td></tr>
</table>
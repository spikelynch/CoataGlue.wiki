## Extending CoataGlue

For any data source, CoataGlue's ingest system consists of a CoataGlue::Source, which contains configuration settings and crosswalk templates for the source, and a CoataGlue::Converter subclass, which does the actual scanning of metadata files and data payloads.

The ingest process is separated in this way so that:

- Multiple data sources can be configured to use the same converter

- New converters are relatively easy to write by extending existing converter classes to handle new data formats.

The best starting point for understanding this system is the documentation for the modules **CoataGlue**, **CoataGlue::Source** and **CoataGlue::Converter** and its subclasses. 

- **[CoataGlue](../blob/master/doc/pod/CoataGlue.md)** - CoataGlue globals

- **[CoataGlue::Source](../blob/master/doc/pod/CoataGlue/Source.md)** - Data source

- **[CoataGlue::Converter](../blob/master/doc/pod/CoataGlue/Converter.md)** - Base class for metadata converters.

  - **[CoataGlue::Converter::FolderCSV](../blob/master/doc/pod/CoataGlue/Converter/FolderCSV.md)** - Metadata in CSV documents

  - **[CoataGlue::Converter::XML](../blob/master/doc/pod/CoataGlue/Converter/XML.md)** - Basic XML metadata

  - **[CoataGlue::Converter::RecursiveXML](../blob/master/doc/pod/CoataGlue/Converter/RecursiveXML.md)** - XML in nested directories

- **[CoataGlue::Dataset](../blob/master/doc/pod/CoataGlue/Dataset.md)** - Datasets

- **[CoataGlue::Datastream](../blob/master/doc/pod/CoataGlue/Datastream.md)** - Datastreams (payload files)

- **[CoataGlue::IDset](../blob/master/doc/pod/CoataGlue/IDset.md)** - Cleans up datastream IDs to be Fedora-compliant

- **[CoataGlue::Person](../blob/master/doc/pod/CoataGlue/Converter.md)** - Researchers

- **[CoataGlue::Repository](../blob/master/doc/pod/CoataGlue/Converter.md)** - Fedora connection

- **[CoataGlue::ID::NaiveSequence](../blob/master/doc/pod/CoataGlue/ID/NaiveSequence.md)** - Basic ID generator

- **[CoataGlue::Test](../blob/master/doc/pod/CoataGlue/Test.md)** - Utilities for test fixtures

- **[Damyata](../blob/master/doc/pod/Damyata.md)** - A simple Dancer app which generates landing pages for datasets based on their ReDBox and Fedora records.


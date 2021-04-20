The following is a description of how our Database is logically setup. Definitions for these can be found in content_management/models.py


### MetadataType
Simple model that contains the name of a type of metadata that users can add to content. For example one possible metadata of type Language would be Spanish.

### Metadata
Contains name of the metadata (ex Spanish) and a foreign key pointing to its type (ex Language)

### Content
Represents SolarSPELL content files. Contains a number of fields like published_date and additional_notes. Also contains a many to many relationship with all its metadata.
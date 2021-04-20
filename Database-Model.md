The following is a description of how our Database is logically setup. Definitions for these can be found in content_management/models.py


### MetadataType
Simple model that contains the name of a type of metadata that users can add to content. For example one possible metadata of type Language would be Spanish.

### Metadata
Contains name of the metadata (ex Spanish) and a foreign key pointing to its type (ex Language)

### Content
Represents SolarSPELL content files. Contains a number of fields like published_date and additional_notes. Also contains a many to many relationship with all its metadata.

### LibLayoutImage
Represents an uploaded image file to be used with the SolarSPELL UI. At time of writing used for the Logo, Library-level, and Module-level banner.

### User
Used to indicate who created a Library Version. At time of writing this is an incomplete feature.

### LibraryModule
Represents an uploaded zip file that can be used as addditional content to the SolarSPELL. Has a foreign key to its image.

### LibraryVersion
Holds all information associated with a Library Version (ex Pacific Islands or East Africa). Has foreign keys to its banner image and user. Also has a many to many field with all its library modules, and all metadata types that should be included in the generated UI.

### LibraryFolder
This is how LibraryVersions store content. LibraryFolders have a foreign key to the version they are part of, as well as to the logo image. It has a many to many relationship with all content stored in the folder. LibraryFolders are recursive, as they contain a foreign key to the parent LibraryFolder. If this foreign key is null the LibraryFolder will be a root level folder.

### Database Diagram
The following is a model diagram that can be generated using `./manage.py graph_models -a -o ./doc/model.png`. The left and middle graphs are what Django and DRF generate for us. The right graph is what is defined in our models.py. The lines between models represent relationships. A line with one dot represents a foreign key on the model with the dot to the model without. A line with two dots represents a many to many relationship. This image is best viewed by opening in a new tab.

![](https://raw.githubusercontent.com/mattjurenka/solarspell-dlms/master/doc/model.png)
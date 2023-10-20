# Items
#### Item
| Responsibilities | Collaborators |
| --- | ---| 
| Holds the name of an Item | Tag |
| Holds the date of acquisition for an Item | ItemDisplayView |
| Holds the make/brand of an Item | ItemDatabase |
| Holds a description of an Item | ItemSet |
| Holds the model of an Item | ItemListFragment |
| Holds the serial number of an Item | |
| Holds the value of an Item | |
| Holds owner comments about an Item | |
| Holds a collection of URI for images of an Item | |
| Holds a collection of Tags 

#### ItemDisplayFragment
| Responsibilities | Collaborators |
| --- | --- | 
| Displays an Item's details such as name, date, description, etc. | Item |
| Displays photos associated with an Item | Tag |
| Has a toggle between view and edit modes | TagManager |
| In edit mode, the user can edit all fields of the item | Gallery |
| Provides input validation for various types of Item data | Camera |
| Allows the user to add new tags to the tag manager by adding new tags to the item| |

#### ItemSet
| Responsibilities | Collaborators |
| --- | --- |
| Stores a set of Items | Item |
| Calculates a total estimated value of the Items in the collection | ItemListView |
|  | ItemFilter | 

#### ItemDatabase
Is a Singlton
| Responsibilities | Collaborators |
| --- | --- | 
| Contains an instance of the Firestore Database with a reference to the Item collection | ItemFilter |
| Contains a reference to a collection of Item Makes | ItemSet |
| Returns an ItemSet after querying the database based on ItemFilter  | ItemDisplayFragment |
| Returns a single Item requested by a key | ItemListFragment |
| Maintains a list of all item makes based on the Makes collection | |
| Returns a list of all item Makes | |
| Deletes an item from the database | |
| Deletes multiple items from the database | |
| Interprets an ItemFilter to create a query for the database | |

#### ItemListFragment
| Responsibilities | Collaborators |
| --- | --- |
| Displays the ItemSet associated with the currently set filter | ItemSet|
| Displays the total estimated value of the ItemSet| ItemListFilterDialog | 
| Allows the user to open individual items to view | ItemDisplayFragment |

## Filtering
#### ItemListFilterDialog
| Responsibilities | Collaborators |
| --- | --- |
| Displays currently set filters in a persistent preview view below the ItemList | ItemFilter |
| Expands after swipe up into an editing screen for the filters applied to the ItemList | TagDatabase |
| Provides an ItemFilter object from the current filtering settings | ItemDatabase | 
| Allows the user to filter by existing tags | |
| Provides an interface for the user to add new tags | | 

#### ItemFilter
| Responsibilities | Collaborators |
| --- | --- |
| Encapsulates the currently selected filters from the ItemListFilterDialog | ItemListFilterDialog |
| | ItemDatabase |

## Tags
#### Tag
| Responsibilities | Collaborators |
| --- | --- |
| Stores name string of Tag | TagManager |
| Stores color code of the Tag |  |

#### TagDatabase
Is a Singlton
| Responsibilities | Collaborators |
| --- | --- |
| Contains an instance of the Firestore Database with a reference to the Tag collection | ItemFilter |
| Maintains a list of Tags based on the contents of the database | TagManager |
| Accepts new tags to add to the database | |
| Deletes tags from the database | |

# Photographs
#### Camera
| Responsibilities | Collaborators |
| --- | --- |
| Initialize and set up API(CameraX) to access the device's camera. | |
| Manage Camera Preview using CameraX | |
| Handle user interactions, like the capture button click. | |
| Capture images and using Image Capture | |
| Save the URI of the photos to the associated Items | Item |

#### Gallery
| Responsibilities | Collaborators |
| --- | --- |
| Create an intent to open the gallery app | ItemDisplayFragment |
| Handle the gallery image selection request and result | |
| Extract the URI of the selected image and save it to the associated item | Item |

#### ImageReader
| Responsibilities | Collaborators |
| --- | --- |
| Process captured images to extract serial numbers | Camera |
| Implement OCR techniques for extracting serial number | |
| Identify barcodes from the captured images | Item |

# User Profile
#### UserProfileFragment
| Responsibilities | Collaborators |
| --- | --- |
| Generate Unique Username | |
| Input and Display Name and Email | |
| Allow edits on Name and Email | |

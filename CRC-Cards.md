# Items
#### Item
| Responsibilities | Collaborators |
| --- | ---| 
| Holds the name of an item | Tag |
| Holds the date of acquisition for an item | |
| Holds the make/brand of an item | |
| Holds a description of an item | |
| Holds the model of an item | |
| Holds the serial number of an item | |
| Holds the value of an item | |
| Holds owner comments about an item | |
| Holds collection of URI for images of an item | |
| Holds a collection of Tags 

#### ItemViewFragment
| Responsibilities | Collaborators |
| --- | --- | 
| Displays an Item's details such as name, date, description, etc. | Item |
| Displays photos associated with an Item | Tag |
| Handles user input to edit or delete Item properties | TagManager |
| Provides input validation for various types of Item data | |
| Facilitates adding and removing photos to an Item | |
| Allows user to add new tags to the tag manager | |

#### ItemSet
| Responsibilities | Collaborators |
| --- | --- |
| Stores a set of Items | Item |
| Calculates a total estimated value of the Items in the collection | ItemListView |
|  | ItemFilter | 

# Item List
## List
#### ItemListFragment
| Responsibilities | Collaborators |
| --- | --- |
| Displays the ItemSet associated by the currently set filter | ItemSet|
| Displays the total estimated value of the ItemSet| ItemListFilterDialog | 

## Filtering
### Filters
#### ItemListFilterDialog
| Responsibilities | Collaborators |
| --- | --- |
| Displays currently set filters in a persistent preview view below the ItemList | ItemFilter |
| Expands after swipe up into an editing screen for the filters applied to the ItemList | TagDatabase |
| Provides an ItemFilter object from the current filtering settings | ItemDatabase | 
| Allows user to filter by existing tags | |
| Provides interface for user to add new tags | | 

#### ItemFilter
| Responsibilities | Collaborators |
| --- | --- |
| Encapsulates the currently selected filters from the ItemListFilterDialog | ItemListFilterDialog | 

### Tags
#### Tag
| Responsibilities | Collaborators |
| --- | --- |
| Stores name string of Tag | TagManager |
| Stores color code of the Tag | |

# Database
## Items
#### ItemDatabase
Is a Singlton
| Responsibilities | Collaborators |
| --- | --- | 
| Contains an instance of the Firestore Database with a reference to the Item collection | ItemFilter |
| Contains a reference to a collection of item Makes | ItemSet |
| Returns an ItemSet after querying database based on ItemFilter  | |
| Returns a single Item requested by a key | |
| Returns a list of all item Makes | |
| Deletes an item from the database | |
| Deletes multiple items from the database | |

## Tags
#### TagDatabase
Is a Singlton
| Responsibilities | Collaborators |
| --- | --- |
| Contains an instance of the Firestore Database with a reference to the Tag collection | ItemFilter |
| Returns name and tag definition for querying database for items. | TagManager |
| Accepts new tags to add to the database | |
| Deletes tags from the database | |

# Photographs
#### Camera
| Responsibilities | Collaborators |
| --- | --- |
| Initialize and set up API(CameraX) to access the device's camera. | |
| Manage Canera Preview usin CameraX | |
| Handle user interactions, like the capture button click. | |
| Capture images and using Image Capture | PhotographManager |
| Save the URI of the photos to the associated Items | Item |

#### Gallery
| Responsibilities | Collaborators |
| --- | --- |
| Create an intent to open the gallery app | |
| Handle the gallery image selection request and result | |
| Extract the URI of the selected image and save it to the associated item | Item |

#### UserProfileFragment
| Responsibilities | Collaborators |
| --- | --- |
| Generate Unique Username | |
| Input and Display Name and Email | |
| Allow edits on Name and Email | |

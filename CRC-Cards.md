# User Profile 
#### Profile Activity
| Responsibilities | Collaborators |
| --- | --- |
| Create Account with Email and Password using Firestore Database | Firebase |
| User Sign In with Email and Password | Firebase |
| Delete Account from Firestore Database | Firebase |

# Scanner Activity
| Responsibilities | Collaborators |
| --- | --- |
| Capture barcodes using camera | Camera |
| Identify barcodes from the captured images | |
| Processes Barcode and transfers data to item details | Item |

# Item  
#### Item View Holder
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

#### ItemListFragment
| Responsibilities | Collaborators |
| --- | --- |
| Displays the Recyclerview | ItemListController |
| Displays the total estimated value of the ItemSet| ItemListFilterDialog | 
| Allows the user to open individual items to view | ItemDisplayFragment |
| Listens for clicks on the ItemViewHolders within the RecyclerView | ItemViewHolder |
| Provides interface to select and delete multiple items | |

#### ItemListController
| Responsibilities | Collaborators |
| --- | --- |
| Initializes first query for the ItemFirestoreAdapter | ItemListFragment |
| Provides the total item set value to the Fragment | ItemSet| 
| Deletes items from the database (will be restructured) | ItemFirestoreAdapter |
| Observes the lifecycle of the ItemListFragment | FirestoreManager |

#### ItemFirestoreAdapter
| Responsibilities | Collaborators | 
| --- | --- |
| Populates the Recyclerview with documents from the Database according to a query | ItemListFragment |
| Attaches click listeners to the ItemViewHolders | ItemViewHolder |


#### FirestoreManager
Singleton
| Responsibilities | Collaborators |
| --- | --- |
| Provides collection references | ItemListController | 
| Maintains a connection to the database | |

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
| | |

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





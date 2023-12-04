# User Profile 
#### Profile Activity
| Responsibilities | Collaborators |
| --- | --- |
| Create Account with Email and Password using Firestore Database | Firebase |
| User Sign In with Email and Password | Firebase |
| Delete Account from Firestore Database | Firebase |

# Scanning Barcodes
#### Scanner Activity
| Responsibilities | Collaborators |
| --- | --- |
| Capture barcodes using camera | Camera Activity |
| Identify barcodes from the captured images | |
| Processes Barcode and transfers data to item details | Item |

# Item  
#### Item View Holder
| Responsibilities | Collaborators |
| --- | ---| 
| Holds the name of an Item | |
| Holds the date of acquisition for an Item | |
| Holds a description of an Item |  |
| Holds a collection of Tags | |
| Holds the value of an Item | |
| Holds the model of an Item |  |
| Holds the serial number of an Item | |
| Holds a collection of URI for images of an Item | |
| Displays one image as a thumbnail of an item | | 


#### Item List Controller
| Responsibilities | Collaborators |
| --- | --- |
| Handles data management and manipulation | ItemListFragment |
| Applies a set of filters to Item List | ItemListFragment |
| Compares two lists of tags lexicographically | AddTagFragment |
| Sorts Item in the list based on specified sort state | ItemListFragment |
| Initializes the first query for the ItemFirestoreAdapter | ItemListFragment |
| Provides the total item set value to the Fragment | ItemSet | 
| Deletes items from the database| ItemFirestoreAdapter |
| Observes the lifecycle of the ItemListFragment | FirestoreManager |
| Allows the user to add new tags to multiple items| AddTagFragment |
| Allows the user to add new tags to the tag manager by adding new tags to the item| AddTagFragment |

#### Item Edit Fragment
| Responsibilities | Collaborators |
| --- | --- | 
| Initializes a button to handle the creation or update of an item in Firestore Database | Firestore | 
| Initializes the image carousel for adding and deleting images | ImageCarousel |
| Allows selection to add images from gallery | Camera Activity |
| Allows to either choose images from the gallery or take pictures | Camera Activity |  
| Creates new tags if they do not already exist in dropdown tag list | AddTagFragment | 
| Validates mandatory fields for an item prior to creation or update | ItemViewHolder | 
 
#### ItemDisplayFragment
| Responsibilities | Collaborators |
| --- | --- | 
| Initializes a button to handle the creation or update of an item in Firestore Database | Firestore | 
| Initializes the image carousel that displays the images associated with the item | ImageCarousel |
| Displays an Item's details such as name, date, description, etc. | Item |
| Displays photos associated with an Item | AddTagFragment |
| In edit mode, the user can edit all fields of the item | ItemEditFragment |
| Provides input validation for various types of Item data | ItemeditFragment |
| Loads item details if editing an existing item | ItemEditFragment |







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





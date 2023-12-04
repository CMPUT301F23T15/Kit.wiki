# User Profile 
#### Profile Activity
| Responsibilities | Collaborators |
| --- | --- |
| Create Account with Email and Password using Firestore Database | Firebase |
| User Sign In with Email and Password | Firebase |
| Delete Account from Firestore Database | Firebase |
| Creates individual user collections | FireStore Manager|

# Firestore Database
#### FirestoreManager
| Responsibilities | Collaborators |
| --- | --- |
| Allows creation of user accounts | Profile Activity |
| Allows deletion of user accounts | Profile Activity |
| Maintains data for each user account | Item |
| Provides collection references | ItemListController | 
| Maintains a connection to the database | |

# Item  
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

#### AddTagFragment
| Responsibilities | Collaborators | 
| --- | --- |
| Add new tags to the database and to item | --- |
| Add tags to all selected items | ItemListFragment |
| Add existing tags if they were selected  | --- |
| Compares two lists of tags lexicographically | ItemListController |
| ItemViewHolder holds a collection of tags | ItemViewHolder |
| Allows the user to add new tags to the tag manager by adding new tags to the item| ItemListController |

#### ItemAdapter
| Responsibilities | Collaborators | 
| --- | --- |
| Implements RecyclerView Adapter for ItemViewHolder | ItemListFragment |
| Attaches click listeners to the ItemViewHolders | ItemViewHolder |
| Exposes the number of items in ItemSet | --- |

# Photographs
#### Camera Activity
| Responsibilities | Collaborators |
| --- | --- |
| Initialize and set up API(CameraX) to access the device's camera. | |
| Manage Camera Preview using CameraX | |
| Handle user interactions, like the capture button click. | |
| Capture image using Image Capture and back camera | |
| Save the URI of the photos to the associated Items | Item |
| Create an intent to open the gallery app | ItemDisplayFragment |
| Handle the gallery image selection request and result | |
| Extract the URI of the selected image and save it to the associated item | Item |


# Scanning Barcodes
#### Scanner Activity
| Responsibilities | Collaborators |
| --- | --- |
| Capture barcodes using camera | Camera Activity |
| Identify barcodes from the captured images | |
| Processes Barcode and transfers data to item details | Item |










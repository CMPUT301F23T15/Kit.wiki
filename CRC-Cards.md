# Items
#### Item
| Responsibilities | Collaborators |
| --- | ---| 
| Holds the name of an item | |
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
| Displays photos associated with an Item | |
| Handles user input to edit or delete Item properties | |
| Provides input validation for various types of Item data | |
| Facilitates adding and removing photos to an Item | |

#### ItemCollection
| Responsibilities | Collaborators |
| --- | --- |
| Stores a collection of Items | Item |
| Calculates a total estimate value of the Items in the collection | ItemListView |
|  |  |

# Item List
## List
#### ItemListFragment
| Responsibilities | Collaborators |
| --- | --- |
| Displays the

## Filtering
### Filters
#### ItemListFilterDialog
| Responsibilities | Collaborators |
| --- | --- |
| Displays currently set filters in a persistent preview view below the ItemList | ItemFilter |
| Expands after swipe up into an editing screen for the filters applied to the ItemList | TagManager |
| Provides an ItemFilter object from the current filtering settings | ItemDatabase | 

#### ItemFilter
| Responsibilities | Collaborators |
| --- | --- |
| Encapsulates the currently selected filters from 

### Tags
#### TagManager
| Responsibilities | Collaborators |
| --- | --- |
| Holds a collection of user-defined tags |  |
| Receives and stores new tag definitions from the User | |
| Deletes tags from the collection | |
| Provides read access to the collection of tags | |

#### Tag
| Responsibilities | Collaborators |
| --- | --- |
| Stores name string of Tag | TagManager |
| Stores color code of the Tag | |

# Database
## Items
#### ItemDatabase
| Responsibilities | Collaborators |
| --- | --- | 
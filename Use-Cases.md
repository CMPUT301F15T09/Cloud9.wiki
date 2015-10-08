### Navigate this page:
1. [UC-Inventory](#inventory)
2. [UC-Friends](#friends)
3. [UC-Browse/Search Inventories of Friends](#browsesearch-inventories-of-friends)
4. [UC-Trade with Friends](#trade-with-Friends)
5. [UC-Photographs of Items](#photographs-of-items)
6. [UC-Offline Behaviour](#offline-behaviour)
7. [UC-Configuration](#configuration)
8. [UC-Account](#account)

# Inventory
|01.01.01| |
|---|---|
| Use Case Name | AddItemToInventory |
| Participating Actors | Owner |
| Goal | Owner adds a new item to his inventory |
| Trigger | Owner wants to add a new item to inventory|
| Precondition | Owner enters the name, quantity, quality, category, visibility, and comments |
| Postcondition | On success, new item is added to inventory |
| Basic Flow | <ol><li>System prompts Owner to enter the name, quantity, quality, category, visibility, and comments.</li><li>Owner enters and submits item information.</li><li>System adds new item to Owner's inventory.</li></ol> |
| Exceptions |&nbsp;&nbsp;2.  If Owner does not enter the item name<br>&nbsp;&nbsp;2.1. System shows an error message<br>&nbsp;&nbsp;2.2. System prompts Owner to enter a name|
| Includes | SetItemVisibility, SetItemCategory |
| Related Artifacts | 01.01.01 |

|01.01.01 / 01.04.01| |
|---|---|
| Use Case Name | EditInventoryItem |
| Participating Actors | Owner |
| Goal | Owner changes the inventory item information |
| Trigger | Owner wants to make some changes to the item in his inventory|
| Precondition |Owner knows the information to be modified |
| Postcondition | On success, the new item information is updated |
| Basic Flow | <ol><li>System displays item information.</li><li>Owner chooses which item information will be edited.</li><li>System prompts Owner to enter new information.</li><li>Owner enters and submits new information.</li><li>System changes the item information.</li></ol> |
| Exceptions | &nbsp;&nbsp;4. If Owner does not enter new information<br>&nbsp;&nbsp;4.1. System does not make any changes to the information<br>&nbsp;&nbsp;4.2. System returns to step 1|
| Includes | SetItemVisibility, SetItemCategory |
| Related Artifacts | 01.01.01,  01.04.01 |

|01.01.01 / 01.05.01| |
|---|---|
| Use Case Name | RemoveInventoryItem |
| Participating Actors | Owner |
| Goal | Owner deletes the inventory item |
| Trigger | Owner chooses to remove an item from their inventory |
| Precondition | Owner knows the item to be deleted and it exists in the inventory |
| Postcondition | On success, the list of inventory items are updated |
| Basic Flow | <ol><li>System shows list of items from the owner’s inventory.</li><li>Owner chooses to remove the item from inventory.</li><li>System prompts the owner to confirm.</li><li>Owner chooses to confirm.</li><li>System removes the item from the owner’s inventory.</li></ol> |
| Exceptions | &nbsp;&nbsp;5. If the item is currently in a pending trade<br>&nbsp;&nbsp;5.1 The system declines the pending trade<br>&nbsp;&nbsp;5.2 The system removes the item from inventory|
| Includes | DeclineTrade |
| Related Artifacts | 01.01.01, 01.05.01 |

|01.02.01| |
|---|---|
| Use Case Name | ViewInventory |
| Participating Actors | Owner |
| Goal | Owner views their inventory and its details |
| Trigger | Owner chooses the Inventory option |
| Precondition | There are items in the owner's inventory |
| Postcondition | On success, Owner’s list of inventory items are displayed |
| Basic Flow | &nbsp;&nbsp;1. System displays the list of items in Owner's inventory. |
| Exceptions | &nbsp;&nbsp;1. If there are no items in the owner's inventory<br>&nbsp;&nbsp;1.1 System returns an error message<br>&nbsp;&nbsp;1.2 System returns to the owner's Profile page|
| Includes | ViewItem |
| Related Artifacts | 01.02.01 |

|01.03.01| |
|---|---|
| Use Case Name | ViewItem |
| Participating Actors | Owner |
| Goal | Owner views an inventory item and its details |
| Trigger | Owner chooses a specific item from their inventory |
| Precondition |  The item exists in inventory and Owner knows the item to be viewed|
| Postcondition | On success, the item's information is displayed |
| Basic Flow | &nbsp;&nbsp;1. System displays the item information. |
| Exceptions | |
| Related Artifacts | 01.03.01 |

|01.03.01 / 03.02.01| |
|---|---|
| Use Case Name | SetItemVisibility |
| Participating Actors | Owner |
| Goal | Owner sets whether or not the item will be publicly displayed |
| Trigger | Owner modifies or adds an item |
| Precondition |  Item exists in the inventory and Owner knows what the visibility should be set as|
| Postcondition | On success, the item will be set to public or private |
| Basic Flow | <ol><li>System prompts the owner to set the item visibility.</li><li>Owner selects one and saves it.</li><li>System updates the item’s visibility.</li></ol> |
| Exceptions | |
| Related Artifacts | 01.03.01, 03.02.01 |

|01.06.01| |
|---|---|
| Use Case Name | SetItemCategory |
| Participating Actors | Owner |
| Goal | Owner selects a category for an item |
| Trigger | Owner modifies or adds an item |
| Precondition |  Item exists in the inventory and the owner knows what category the item should be set as|
| Postcondition | On success, the item will be in a category |
| Basic Flow | <ol><li>System prompts the owner to set the item's category by choosing from ten options</li><li>Owner selects one and saves it.</li><li>System updates the item’s category.</li></ol> |
| Exceptions | |
| Related Artifacts | 01.06.01 |

[Top](#navigate-this-page)
***

# Friends

[Top](#navigate-this-page)
***

# Browse/Search Inventories of Friends

[Top](#navigate-this-page)
***

# Trade with Friends

[Top](#navigate-this-page)
***

# Photographs of Items

[Top](#navigate-this-page)
***

# Offline Behaviour

[Top](#navigate-this-page)
***

# Configuration

[Top](#navigate-this-page)
***

# Account
|11.01.01||
|---|---|
| Use Case Name | <b>CreateAccount</b> |
| Participating Actors | Borrower, Owner |
| Goal | Borrower or owner has an account |
| Trigger | Borrower or owner chooses the Create New Account option |
| Precondition | Borrower or owner has the application |
| Postcondition | Borrower or owner has an account and becomes a user of the application |
| Basic Flow | <ol><li>System prompts borrower or owner to enter username, password, and email address.</li><li>Borrower or owner enters and submits the information.</li><li>System saves user information and logs user into the system</li></ol> |
| Exceptions | &nbsp;&nbsp;2. If borrower or owner leaves one of the information blank<br>&nbsp;&nbsp;2.1. System prompts error message.<br>&nbsp;&nbsp;2.2. System returns to step 1. |
| Constraints | Username is unique |
| Related Artifacts | 11.01.01 |

| 11.02.01 | |
|---|---|
| Use Case Name | <b>Login</b> |
| Participating Actors | User |
| Goal | User accesses the system |
| Trigger | User requests to login | 
| Precondition | User has account and is not logged into the system | 
| Postcondition | User is logged into the system |
| Basic Flow |<ol><li>System requests user to enter his username and password</li><li>User enters and submits his username and password</li><li>System validates user and logs user into the system</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If username or password does not match<br>&nbsp;&nbsp;3.1. System displays an error message.<br>&nbsp;&nbsp;3.2. System returns to step 1. |
| Extends | CreateAccount |
| Related Artifacts | 11.02.01 |


| 11.03.01 | |
|---|---|
| Use Case Name | <b>Logout</b> |
| Participating Actors | User |
| Goal | User is logged out from the application |
| Trigger | User is done using the application |
| Precondition | User is logged in |
| Postcondition | User is logged out |
| Basic Flow |<ol><li>User chooses to Logout</li><li>System displays a logout prompt</li><li>User decided to logout from the application</li><li>System logs the user out and sends user to login page</li></ol>
| Exceptions | |
| Includes | Login |
| Related Artifacts | 11.03.01 |

[Top](#navigate-this-page)
***





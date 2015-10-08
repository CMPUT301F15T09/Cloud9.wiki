# Use Case Specifications

## Browsing Inventories of Friends

|03.01.01| |
|---|---|
| Use Case Name | SearchFriendInventory |
| Participating Actors | Borrower |
| Goal | Borrower can browse the inventory of their friend |
| Trigger | Borrower chooses the Search Inventory option |
| Precondition |  Owner is friend of Borrower, Owner's inventory exists, and Owner shares some of their items |
| Postcondition | On success, the owner's inventory information is displayed |
| Basic Flow | &nbsp;&nbsp;1. System displays Owner’s inventory of items that are publicly shared. |
| Exceptions | &nbsp;&nbsp;1. If no items are publicly shared or the owner does not have any items in their inventory<br>&nbsp;&nbsp;1.1 System displays an error message and returns to the owner's profile |
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

|03.01.02| |
|---|---|
| Use Case Name | BrowseInventoryByCategory |
| Participating Actors | Borrower |
| Goal | Borrower views a friend inventory by category |
| Trigger | Borrower is viewing an inventory and chooses to search by category |
| Precondition |  Owner is a friend of Borrower, Owner's inventory exists, and Owner shares some of their items |
| Postcondition | On success, the friend inventory information is displayed by category |
| Basic Flow | <ol><li>System prompts Borrower to choose a category from a list.</li><li>Borrower chooses a category.</li><li>System displays a list of items in that category.</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If the owner has no items that are publicly shared in that category<br>&nbsp;&nbsp;3.1 System displays an error message and returns to the inventory page |
| Qualities | |
| Constraints | |
| Includes | SearchFriendInventory |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

|03.01.03| |
|---|---|
| Use Case Name | BrowseInventoryByText |
| Participating Actors | Borrower |
| Goal | Borrower views a friend inventory after entering a textual query|
| Trigger | Borrower is viewing an inventory and chooses to search by name |
| Precondition |  Owner is a friend of Borrower, Owner's inventory exists, Owner shares some of their items, and Borrower knows part of the item name they want to search for |
| Postcondition | On success, Borrower will view items in a friend inventory that matches the textual query |
| Basic Flow | <ol><li>System prompts Borrower to enter a textual query.</li><li>Borrower submits a textual query.</li><li>System displays a list of items that matches the query.</li></ol> |
| Exceptions | &nbsp;&nbsp;2. If the borrower does not enter any text<br>&nbsp;&nbsp;2.1 System displays an error message and returns to the inventory page<br>&nbsp;&nbsp;3. If the owner has no items that are publicly shared and matches the textual query<br>&nbsp;&nbsp;3.1 System displays an error message and returns to the inventory page |
| Qualities | |
| Constraints | |
| Includes | SearchFriendInventory |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |
# Use Case Specifications: Inventory

## Inventory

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
| Qualities | |
| Constraints | |
| Includes | SetItemVisibility, SetItemCategory |
| Extends | |
| Related Artifacts | 01.01.01 |
| Notes | |
| Open Issues | |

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
| Qualities | |
| Constraints | |
| Includes | SetItemVisibility, SetItemCategory |
| Extends | |
| Related Artifacts | 01.01.01,  01.04.01 |
| Notes | |
| Open Issues | |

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
| Qualities | |
| Constraints | |
| Includes | DeclineTrade |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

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
| Qualities | |
| Constraints | |
| Includes | ViewItem |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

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
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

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
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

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
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |
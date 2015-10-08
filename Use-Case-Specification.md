# Use Case Specifications

## Inventory

|01.01.01| |
|---|---|
| Use Case Name | AddItemToInventory |
| Participating Actors | Owner |
| Goal | Owner adds new item to his inventory |
| Trigger | Owner wants to add new item to inventory|
| Precondition |Owner enters the name, quantity, quality, category, visibility, and comment |
| Postcondition | On success, new item added to inventory |
| Basic Flow | <ol><li>System prompts owner to enter the name, quantity, quality, category, visibility, and comment.</li><li>Owner enters and submits item information.</li><li>System adds new item to owner inventory.</li></ol> |
| Exceptions | <ul><li>2.0. If owner does not enter the item name</li><li>2.1. System shows an error message</li><li>2.2. System prompts owner to enter a name</li></ul>|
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
| Basic Flow | <ol><li>System displays item information.</li><li>Owner chooses which item information will be edited.</li><li>System prompts owner to enter new information.</li><li>Owner enters and submits new information.</li><li>System makes a change for item information.</li></ol> |
| Exceptions | <ul><li>4.0 If owner does not enter new information</li><li>4.1. System does not make any changes to the information</li><li>4.2. System returns to step 1.</li></ul>|
| Qualities | |
| Constraints | |
| Includes | SetItemVisibility, SetItemCategory |
| Extends | |
| Related Artifacts | 01.01.01,  01.04.01 |
| Notes | |
| Open Issues | |

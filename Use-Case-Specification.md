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

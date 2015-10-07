# Use Case Specifications

## Inventory
|Use Case Name|AddItemToInventory|
|Participating Actors|Owner|
|Goal|Owner adds new item to his inventory|
|Trigger|Owner wants to add new item to inventory|
|Precondition|Owner enters the name, quantity, quality, category, visibility, and comment|
|Postcondition|On success, new item added to inventory|
|Basic Flow|1. System prompts owner to enter the name, quantity, quality, category, visibility, and comment.
2. Owner enters and submits item information.
3. System adds new item to owner inventory. |
|Exceptions|2. If owner does not enter the item name
2.1. System shows an error message
2.2. System prompts owner to enter a name|
|Includes|SetItemVisibility, SetItemCategory|
|Related Artifacts|01.01.01|
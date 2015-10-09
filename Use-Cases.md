### Navigate this page:
1. [UC-Inventory](#inventory)
2. [UC-Friends](#friends)
3. [UC-Browse/Search Inventories of Friends](#browsesearch-inventories-of-friends)
4. [UC-Trade with Friends](#trade-with-friends)
5. [UC-Photographs of Items](#photographs-of-items)
6. [UC-Offline Behaviour](#offline-behaviour)
7. [UC-Configuration](#configuration)
8. [UC-Account](#account)

# Inventory
|01.01.01| |
|---|---|
| Use Case Name | <b>AddItemToInventory</b> |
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
| Use Case Name | <b>EditInventoryItem</b> |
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
| Use Case Name | <b>RemoveInventoryItem</b> |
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
| Use Case Name | <b>ViewInventory</b> |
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
| Use Case Name | <b>ViewItem</b> |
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
| Use Case Name | <b>SetItemVisibility</b> |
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
| Use Case Name | <b>SetItemCategory</b> |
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
|02.01.01| |
|---|---|
| Use Case Name | <b>SearchUsername</b> |
| Participating Actors | Owner |
| Goal | Owner finds another user |
| Trigger | Owner chooses the Search option |
| Precondition |  Owner knows at least part of the username to be searched |
| Postcondition | On success, a list of usernames matching the query is shown |
| Basic Flow | <ol><li>System asks Owner for the username they want to search for.</li><li>Owner submits username.</li><li>System displays a list of matching users.</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If there are no users that match the query<br>&nbsp;&nbsp;3.1. System displays an error message<br>&nbsp;&nbsp;3.2. System returns to step 1|
| Related Artifacts | 02.01.01 |

|02.02.01| |
|---|---|
| Use Case Name | <b>AddFriend</b> |
| Participating Actors | Owner, User |
| Goal | Owner adds user to his friend list |
| Trigger | Owner chooses the Add Friend option |
| Precondition |  User exists |
| Postcondition | On success, user is added to owner’s friend list |
| Basic Flow | <ol><li>System sends a friend request to the user.</li><li>System prompts user to respond to the friend request.</li><li>User chooses to accept.</li><li>System adds both users onto their respective friend lists.</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If the user chooses to decline the request<br>&nbsp;&nbsp;3.1. The system removes the request from the user’s friend request list |
| Related Artifacts | 02.02.01 |

|02.03.01| |
|---|---|
| Use Case Name | <b>RemoveFriend</b> |
| Participating Actors | Owner, User |
| Goal | Owner deletes User from their friend list |
| Trigger | Owner chooses the Remove Friend option |
| Precondition |  User is in the owner's friend list |
| Postcondition | On success, User is removed from Owner’s friend list |
| Basic Flow | <ol><li>System prompts Owner to confirm the deletion.</li><li>Owner chooses to confirm removal.</li><li>System deletes User from Owner’s friend list and deletes Owner from User’s friend list.</li></ol> |
| Exceptions | |
| Related Artifacts | 02.03.01 |

|02.04.01| |
|---|---|
| Use Case Name | <b>ViewPersonalProfile</b> |
| Participating Actors | Owner or Borrower |
| Goal | Owner or Borrower views their personal profile |
| Trigger | Owner or borrower chooses the Profile option |
| Precondition | Owner or Borrower has an account |
| Postcondition | On success, Owner or Borrower’s profile is displayed |
| Basic Flow | &nbsp;&nbsp;1. System displays the Owner or Borrower’s profile. |
| Exceptions | |
| Related Artifacts | 02.04.01 |

|02.05.01| |
|---|---|
| Use Case Name | <b>ViewOtherProfile</b> |
| Participating Actors | Owner or Borrower, User |
| Goal | Owner or borrower views the profile of anyone that they knows of including friends |
| Trigger | Owner or borrower chooses a name from a list of users |
| Precondition | The owner or borrower can search for the user or has them on their friend list |
| Postcondition | On success, User's profile is displayed |
| Basic Flow | <ol><li>System prompts owner or borrower with a list of options (including “View Profile”).</li><li>Owner or borrower chooses to view the user’s profile.</li><li>System displays the user’s profile.</li></ol> |
| Exceptions | |
| Related Artifacts | 02.05.01 |

[Top](#navigate-this-page)
***

# Browse/Search Inventories of Friends
|03.01.01| |
|---|---|
| Use Case Name | <b>SearchFriendInventory</b> |
| Participating Actors | Borrower |
| Goal | Borrower can browse the inventory of their friend |
| Trigger | Borrower chooses the Search Inventory option |
| Precondition |  Owner is friend of Borrower, Owner's inventory exists, and Owner shares some of their items |
| Postcondition | On success, the owner's inventory information is displayed |
| Basic Flow | &nbsp;&nbsp;1. System displays Owner’s inventory of items that are publicly shared. |
| Exceptions | &nbsp;&nbsp;1. If no items are publicly shared or the owner does not have any items in their inventory<br>&nbsp;&nbsp;1.1 System displays an error message and returns to the owner's profile |
| Related Artifacts | 03.01.01 |

|03.01.02| |
|---|---|
| Use Case Name | <b>BrowseInventoryByCategory</b> |
| Participating Actors | Borrower |
| Goal | Borrower views a friend inventory by category |
| Trigger | Borrower is viewing an inventory and chooses to search by category |
| Precondition |  Owner is a friend of Borrower, Owner's inventory exists, and Owner shares some of their items |
| Postcondition | On success, the friend inventory information is displayed by category |
| Basic Flow | <ol><li>System prompts Borrower to choose a category from a list.</li><li>Borrower chooses a category.</li><li>System displays a list of items in that category.</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If the owner has no items that are publicly shared in that category<br>&nbsp;&nbsp;3.1 System displays an error message and returns to the inventory page |
| Includes | SearchFriendInventory |
| Related Artifacts | 03.01.02 |

|03.01.03| |
|---|---|
| Use Case Name | <b>BrowseInventoryByTextQuery</b> |
| Participating Actors | Borrower |
| Goal | Borrower views a friend inventory after entering a textual query|
| Trigger | Borrower is viewing an inventory and chooses to search by name |
| Precondition |  Owner is a friend of Borrower, Owner's inventory exists, Owner shares some of their items, and Borrower knows part of the item name they want to search for |
| Postcondition | On success, Borrower will view items in a friend inventory that matches the textual query |
| Basic Flow | <ol><li>System prompts Borrower to enter a textual query.</li><li>Borrower submits a textual query.</li><li>System displays a list of items that matches the query.</li></ol> |
| Exceptions | &nbsp;&nbsp;2. If the borrower does not enter any text<br>&nbsp;&nbsp;2.1 System displays an error message and returns to the inventory page<br>&nbsp;&nbsp;3. If the owner has no items that are publicly shared and matches the textual query<br>&nbsp;&nbsp;3.1 System displays an error message and returns to the inventory page |
| Includes | SearchFriendInventory |
| Related Artifacts | 03.01.03 |

[Top](#navigate-this-page)
***

# Trade with Friends
|03.01.01| |
|---|---|
| Use Case Name | <b>OfferTradeWithFriends</b> |
| Participating Actors | Borrower, owner |
| Goal | Borrower offers a trade with an owner, and the trade consists of an item from owner’s inventory and 0 or more items from the borrower’s inventory |
| Trigger | Borrower chooses trade option on an item in owner’s inventory. |
| Precondition |  The item traded exists in owner’s inventory. |
| Postcondition | A trade request is sent to the owner. |
| Basic Flow | <ol><li>System prompts the borrower to choose 0 or more items from the borrower’s inventory</li><li> Borrower selects the item in his inventory that he wants to trade.</li><li>System sends a trade request to owner</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.01.01 |

|03.02.01| |
|---|---|
| Use Case Name | <b>GetTradeNotifications</b> |
| Participating Actors | Owner|
| Goal | Owner get the trade request notification |
| Trigger | Borrower sends a trade request to owner |
| Precondition |  The trade request exists. |
| Postcondition | Trade request displays to the owner. |
| Basic Flow | <ol><li>System presents trade to owner</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.02.01 |

|03.03.01| |
|---|---|
| Use Case Name | <b>AcceptTrade</b> |
| Participating Actors | Owner|
| Goal | Owner accepts the trade. |
| Trigger | Owner get the trade notification. |
| Precondition |  The trade exists. |
| Postcondition | The trade is accepted. |
| Basic Flow | <ol><li>System prompts the owner to accept trade or not.</li><li>Owner accepts trade.</li><li>System creates a transaction.</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.03.01 |

|03.03.01| |
|---|---|
| Use Case Name | <b>DeclineTrade</b> |
| Participating Actors | Owner|
| Goal | Owner declines trade. |
| Trigger | Owner get the trade notification. |
| Precondition |  The trade exists. |
| Postcondition | The trade is declined. |
| Basic Flow | <ol><li>System prompts the owner to accept trade or not.</li><li>Owner declines trade</li><li>System removes the transaction from notification list.</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.03.01 |

|03.04.01| |
|---|---|
| Use Case Name | <b>OfferCounterTrade</b> |
| Participating Actors | Owner, borrower|
| Goal | Owner offers a counter trade initialized with the items of the declined trade. |
| Trigger | Owner declines the trade from borrower and chooses to offer a counter trade. |
| Precondition |  The trade is declined. |
| Postcondition | A counter trade request is sent to borrower. |
| Basic Flow | <ol><li>System send a counter-trade to the borrower</li><li>Borrower gets counter-trade notification.</li></ol> |
| Exceptions | |
| Includes | |
| Related Artifacts | 03.04.01 |

|03.05.01| |
|---|---|
| Use Case Name | <b>EditTrade</b> |
| Participating Actors | Owner or borrower|
| Goal | Owner or borrower edits trade info. |
| Trigger | Owner or borrower chooses edit option of the trade |
| Precondition |  The trade exists. |
| Postcondition | The trade info updates. |
| Basic Flow | <ol><li>System displays trade info.</li><li> Owner chooses which trade info will be edited.</li><li>System prompts owner to enter new info.</li><li>Owner enters and submits new info.</li><li>System makes a change for trade info.</li></ol> |
| Exceptions | &nbsp;&nbsp;4. If owner does not enter new info<br>&nbsp;&nbsp;4.1. System does not make any changes to the info<br>&nbsp;&nbsp;4.2. System returns to step 1. |
| Includes | |
| Related Artifacts | 03.05.01 |

|03.06.01| |
|---|---|
| Use Case Name | <b>DeleteTrade</b> |
| Participating Actors | Borrower |
| Goal | Borrower deletes the trade |
| Trigger | Borrower chooses remove option of trade |
| Precondition |  The trade exists. |
| Postcondition | On success, the list of trades updated |
| Basic Flow | <ol><li>System prompts the borrower to confirm</li><li> Borrower chooses to confirm</li><li>System removes the trade.</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.06.01 |

|03.07.01| |
|---|---|
| Use Case Name | <b>EmailTradeInfo</b> |
| Participating Actors | Owner, borrower |
| Goal | Owner and borrower got emails of trade info. |
| Trigger | Owner chooses accept option of trade notification. |
| Precondition |  Owner accepts the trade. |
| Postcondition | On success, owner and borrower got emails of trade info. |
| Basic Flow | <ol><li> System prompts owner to comment for how to continue on with the trade</li><li> Owner submits comment.</li><li>System sends email to owner and borrower.</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.07.01 |

|03.08.01 / 03.09.01| |
|---|---|
| Use Case Name | <b>BrowsePastTrades</b> |
| Participating Actors | Owner or borrower |
| Goal | Owner or borrower’s past trades display. |
| Trigger | Owner or borrower choose past trades option |
| Precondition | Owner or borrower has past trades |
| Postcondition | On success, owner or borrower’s past trades displays. |
| Basic Flow | <ol><li>System shows the past trades.</li></ol> |
| Exceptions | &nbsp;&nbsp;1. If the owner or borrower has no past trades<br>&nbsp;&nbsp;1.1. System displays an error message and returns to main history |
| Includes | |
| Related Artifacts | 03.08.01, 03.09.01 |

|03.08.01 / 03.09.01| |
|---|---|
| Use Case Name | <b>BrowseCurrentTrades</b> |
| Participating Actors | Owner or borrower|
| Goal | Owner or borrower’s current trades display. |
| Trigger | Owner or borrower choose current trades option |
| Precondition |  Owner or borrower currently makes trades |
| Postcondition | On success, owner or borrower’s current trades displays. |
| Basic Flow | <ol><li> System shows the current trades.</li></ol> |
| Exceptions |  |
| Includes | |
| Related Artifacts | 03.08.01, 03.09.01 |

|03.08.01 / 03.09.01| |
|---|---|
| Use Case Name | <b>BrowseMySentTrades</b> |
| Participating Actors | Owner or borrower|
| Goal | Owner or borrower’s trades he offered displays. |
| Trigger | Owner or borrower choose his trades option |
| Precondition |  Owner or borrower has trades they have offered |
| Postcondition | On success, owner or borrower’s trades he offered displayed. |
| Basic Flow | <ol><li>  System shows trades that the owner or borrower has made before</li></ol> |
| Exceptions | &nbsp;&nbsp;1. If the owner or borrower |
| Includes | |
| Related Artifacts | 03.08.01, 03.09.01 |

|03.08.01 / 03.09.01| |
|---|---|
| Use Case Name | <b>BrowseTradesOfferedToMe</b> |
| Participating Actors | Owner or borrower|
| Goal | Owner or borrower’s trades offered to him displays |
| Trigger | Owner or borrower wants to know trades offered to him |
| Precondition |  Owner or borrower has pending trades |
| Postcondition | On success, owner or borrower’s trades offered to him displayed. |
| Basic Flow | <ol><li>  System shows the trades offered to him.</li></ol> |
| Exceptions |  |
| Includes | BrowseCurrentTrade, BrowsePastTrade |
| Related Artifacts | 03.08.01, 03.09.01 |

[Top](#navigate-this-page)
***

# Photographs of Items
| 06.01.01 / 06.04.01 | |
|---|---|
| Use Case Name | <b>AttachItemPhotograph</b> |
| Participating Actors | Owner |
| Goal | Owner attaches photographs of items to the item |
| Trigger | Owner has gallery and item photos on it |
| Precondition | Owner wants to add or modify item |
| Postcondition | On success, item photographs attached to the item |
| Basic Flow |<ol><li>System prompts owner to attach photographs</li><li>Owner selects photography from gallery</li><li>System attached photography to the item</li></ol> |
| Exceptions | |
| Constraints | Image file to be under 65536 bytes in size |
| Related Artifacts | 06.01.01, 06.04.01 |

| 06.02.01 | |
|---|---|
| Use Case Name | <b>ViewItemPhotograph</b> |
| Participating Actors | Owner |
| Goal | Owner views the attached photographs of item |
| Trigger | Owner views on item |
| Precondition | Item has photographs attached |
| Postcondition | On success, the photographs of the item displayed |
| Basic Flow | <ol><li>Owner selects on item</li><li>System displays item information and its photographs</li></ol> |
| Exceptions | |
| Includes | DeleteItemPhotograph |
| Related Artifacts | 06.02.01 |

| 06.03.01 | |
|---|---|
| Use Case Name | <b>DeleteItemPhotograph</b> |
| Participating Actors | Owner |
| Goal | Owner deletes any attached photographs on an item |
| Trigger | Item has unclear photographs attached |
| Precondition | Item has photographs attached |
| Postcondition | On success, item photographs removed from the attachment |
| Basic Flow | <ol><li>System displays item information and its photographs</li><li>Owner selects on the unclear photograph</li><li>System prompts owner whether he wants to delete the photo</li><li>Owner agrees to delete the photo</li><li>System removes the photo from item</li></ol> |
| Exceptions | |
| Related Artifacts | 06.03.01 |

| 06.05.01 / 10.01.01 | |
|---|---|
| Use Case Name | <b>EnablePhotographDownload</b> |
| Participating Actors | User |
| Goal | User can see item photographs |
| Trigger | User chooses the Setting option |
| Precondition | Item has photos |
| Postcondition | On success, item photographs displayed |
| Basic Flow | <ol><li>User goes to his setting</li><li>System displays user’s setting</li><li>User enables the photograph download</li><li>System shows item photographs</li></ol> |
| Exceptions | |
| Related Artifacts | 06.05.01, 10.01.01 |

| 06.05.01 / 10.01.01 | |
|---|---|
| Use Case Name | <b>DisablePhotographDownload</b> |
| Participating Actors | User |
| Goal | User cannot see item photographs |
| Trigger | User chooses the Setting option |
| Precondition | Item has photos |
| Postcondition | On success, item photographs will not be displayed |
| Basic Flow | <ol><li>User goes to his setting</li><li>System displays user’s setting</li><li>User disables the photograph download</li><li>System does not show item photographs</li></ol> |
| Exceptions | |
| Related Artifacts | 06.05.01,  10.01.01 |

[Top](#navigate-this-page)
***

# Offline Behaviour
| 09.01.01 | |
|---|---|
| Use Case Name | <b>MakeInventoryItemsOffline</b> |
| Participating Actors | Owner |
| Goal | Owner creates inventory items while offline, and pushes application and expenses information online once he gets connectivity |
| Trigger | Owner chooses to add a new item to inventory |
| Precondition | Owner has a new item to create, but does not have a connectivity in his phone |
| Postcondition | On success, item is added automatically while owner gets connectivity |
| Basic Flow | <ol><li>System prompts the owner with item detail prompts (implements AddItemToInventory)</li><li>Owner enters the information and submits it to the system</li><li>System saves the information and adds it to the owner’s inventory once the owner is reconnected</li></ol> |
| Exceptions | |
| Extends | AddItemToInventory |
| Related Artifacts | 09.01.01 |

| 09.02.01 | |
|---|---|
| Use Case Name | <b>MakeTradeOffline</b> |
| Participating Actors | Borrower |
| Goal | Borrower requests a trade offline and the system will send the request online once the borrower gets connected |
| Trigger | Borrower chooses to make a trade while they are not connected |
| Precondition | Borrower would like to make a trade request with a friend, borrower knows what item they would like from their friend, the borrower is not connected |
| Postcondition | On success, the trade request is made once the borrower is online |
| Basic Flow | <ol><li>System prompts the borrower for information regarding the trade request (implements OfferTradeWithFriends)</li><li>Borrower enters the information</li><li>System saves the information and sends the trade request when the borrower is online</li></ol> |
| Exceptions | |
| Extends | OfferTradeWithFriends |
| Related Artifacts | 09.02.01 |

| 09.03.01 | |
|---|---|
| Use Case Name | <b>BrowseFriendInventoryOffline</b> |
| Participating Actors | Owner |
| Goal | Owner is able to view friend inventories offline that have been previously viewed while online |
| Trigger | Owner chooses to view a friend inventory |
| Precondition | Owner has viewed the inventory before and the system has the inventory cached in its memory |
| Postcondition | On success, the owner sees their friend’s inventory list |
| Basic Flow | <ol><li>System displays saved friend inventory</li></ol> |
| Exceptions | |
| Related Artifacts | 09.03.01 |

[Top](#navigate-this-page)
***

# Configuration
| 10.02.01 | |
|---|---|
| Use Case Name | <b>EditProfile</b> | 
| Participating Actors | User |
| Goal | User changes their profile information |
| Trigger | User chooses the Edit Profile option |
| Precondition | User has an account, and user knows the information they want to change |
| Postcondition | On success, the user’s profile information is changed |
| Basic Flow |<ol><li>System displays user’s profile</li><li>User chooses to edit his profile</li><li>System prompts user to enter new information</li><li>User enters and submits new information</li><li>System makes a change for user profile</li></ol> |
| Exceptions | &nbsp;&nbsp;4. If user does not enter new information<br>&nbsp;&nbsp;4.1. System does not make any changes to the information<br>&nbsp;&nbsp;4.2. System returns to step 1. |
| Related Artifacts | 10.02.01 |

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
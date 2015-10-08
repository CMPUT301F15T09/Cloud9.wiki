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
# Friends
# Browse/Search Inventories of Friends
# Trade with Friends
# Photographs of Items
# Offline Behaviour
# Configuration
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

***







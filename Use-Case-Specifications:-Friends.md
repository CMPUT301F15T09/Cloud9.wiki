# Use Case Specifications

## Friends

|02.01.01| |
|---|---|
| Use Case Name | SearchUsername |
| Participating Actors | Owner |
| Goal | Owner finds another user |
| Trigger | Owner chooses the Search option |
| Precondition |  Owner knows at least part of the username to be searched |
| Postcondition | On success, a list of usernames matching the query is shown |
| Basic Flow | <ol><li>System asks Owner for the username they want to search for.</li><li>Owner submits username.</li><li>System displays a list of matching users.</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If there are no users that match the query<br>&nbsp;&nbsp;3.1. System displays an error message<br>&nbsp;&nbsp;3.2. System returns to step 1|
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

|02.02.01| |
|---|---|
| Use Case Name | AddFriend|
| Participating Actors | Owner, User |
| Goal | Owner adds user to his friend list |
| Trigger | Owner chooses the Add Friend option |
| Precondition |  User exists |
| Postcondition | On success, user is added to owner’s friend list |
| Basic Flow | <ol><li>System sends a friend request to the user.</li><li>System prompts user to respond to the friend request.</li><li>User chooses to accept.</li><li>System adds both users onto their respective friend lists.</li></ol> |
| Exceptions | &nbsp;&nbsp;3. If the user chooses to decline the request<br>&nbsp;&nbsp;3.1. The system removes the request from the user’s friend request list |
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

|02.03.01| |
|---|---|
| Use Case Name | RemoveFriend|
| Participating Actors | Owner, User |
| Goal | Owner deletes User from their friend list |
| Trigger | Owner chooses the Remove Friend option |
| Precondition |  User is in the owner's friend list |
| Postcondition | On success, User is removed from Owner’s friend list |
| Basic Flow | <ol><li>System prompts Owner to confirm the deletion.</li><li>Owner chooses to confirm removal.</li><li>System deletes User from Owner’s friend list and deletes Owner from User’s friend list.</li></ol> |
| Exceptions | |
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

|02.04.01| |
|---|---|
| Use Case Name | ViewPersonalProfile|
| Participating Actors | Owner or Borrower |
| Goal | Owner or Borrower views their personal profile |
| Trigger | Owner or borrower chooses the Profile option |
| Precondition | Owner or Borrower has an account |
| Postcondition | On success, Owner or Borrower’s profile is displayed |
| Basic Flow | &nbsp;&nbsp;1. System displays the Owner or Borrower’s profile. |
| Exceptions | |
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |

|02.05.01| |
|---|---|
| Use Case Name | ViewOtherProfile|
| Participating Actors | Owner or Borrower, User |
| Goal | Owner or borrower views the profile of anyone that they knows of including friends |
| Trigger | Owner or borrower chooses a name from a list of users |
| Precondition | The owner or borrower can search for the user or has them on their friend list |
| Postcondition | On success, User's profile is displayed |
| Basic Flow | <ol><li>System prompts owner or borrower with a list of options (including “View Profile”).</li><li>Owner or borrower chooses to view the user’s profile.</li><li>System displays the user’s profile.</li></ol> |
| Exceptions | |
| Qualities | |
| Constraints | |
| Includes | |
| Extends | |
| Related Artifacts | |
| Notes | |
| Open Issues | |
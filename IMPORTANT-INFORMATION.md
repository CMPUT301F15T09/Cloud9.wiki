As per conversation with Dr. Hindle on November 20:
<br><br>
Since we are using gift cards for our application, the item will not have a "Borrowed" state and does not have to be returned or available again. As a result, the "In-progress" trade state also does not apply since "a trade is considered current and in-progress when the item is borrowed" (US04.11.01). In other words, the "In-progress" state is only supposed to be applied when the trade has been accepted, traded, and waiting for the item to be returned. Since our items are not supposed to be returned, we will never be using this trade state.
<br><br>
The following user stories have been affected or changed:
<br>
<ol><b>US04.10.01:</b> "As an owner, I can set a trade to complete when the borrower returns the item and the item is now available again".
<ol>-The owner will be able to set the trade to complete once the trade is made. We will not have to worry about the items being returned. </ol>
</ol>
<ol><b>US04.11.01:</b> "As an owner or borrower, a trade is considered current and in-progress when the item is borrowed."
<ol>-This user story does not apply since the item is never in a "borrowed" state.</ol>
</ol>
<ol><b>US04.12.01:</b> "As an owner or borrower, I should be able to browse in-progress trades, and complete trades."
<ol>-The owner and borrower will be able to view completed trades, but in-progress trades will not exist.</ol>
</ol>
<br>
<b>TLDR: We have no "In-progress" trade state so don't worry about it or use it.</b>
<br><br>
Our definitions of trade states:
<br>
<ol><b>Completed Trade</b> - Trades that have been accepted and the items have been traded. These do not include declined trades.</ol>
<ol><b>Current Trade</b> - Trades that are pending/offered or accepted but the items have yet to be traded.</ol>
<ol><b>Past Trade</b> - Trades that have been accepted or declined.</ol>
<br>
In other words, the sequence for the trade states are as follows:
<br>
<ol><b>Current</b> Trades:
<ol><b>Pending</b> and <b>Offered</b> - Borrower offers a trade to the Owner. <b>Borrower</b> has a <b>pending</b> trade and <b>Owner</b> has an <b>offered</b> trade.</ol>
<ol><b>Accepted</b>- If Owner accepts the trade, then <b>Owner and Borrower</b> will have an <b>accepted</b> trade.</ol>
</ol>
<ol><b>Past</b> Trades:
<ol><b>Declined</b> - If Owner declines the trade, then <b>Owner and Borrower</b> will have a <b>declined</b> trade (the trade is still declined when the owner offers a counter trade).</ol>
<ol><b>Completed</b>- If the Owner accepts the trade, and after Owner and Borrower trades their items, then the Owner can set the trade to complete. The <b>Owner and Borrower</b> will then have a <b>completed</b> trade. A trade is only considered complete when the owner accepts the trade AND the items are traded. A <b>declined</b> trade is NOT a <b>completed</b> trade. Note that a completed trade is also still an <b>accepted</b> trade (technically speaking).</ol>
</ol>

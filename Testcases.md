### Main Functionality Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|001| On web interface, all the camera waiting room pages and locates a number next to string "Number of people spotted: " | Pass | PURPOSE, CURRENT |
|002| On web interface, on the camera waiting room pages it looks for data underneath that would have the number of people on that day between certain times and the average number of people displayed | Pass | COMPARE-AVG |
|003| On the web interface, in the graph pages it checks if a graph is present and historical data according to day, week, month trend data is available | Pass | HISTORY-GRAPH |
|004| On web interface, on the camera waiting room pages the number of people spotted on the web page matches a query made to the database at that specific date and time | Pass | QUERY |

### User Management Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|005| Create a user account on the database and then log in to the website | Pass | ACT-CREATE |
|006| On an already created user, it will change the password for the user and then login to the system | Pass | PWD-CHANGE |
|007| Logs in from a pre-created user account from the database into the web interface | Pass | LOGIN|
|008| While a user is signed in, it will logout a user | Pass | LOGOUT |
|009| While a user is signed in, they access a DMV location and check if there is a people count on all waiting room pages | Pass | PERMISION-GIVE |
|010| While a user is signed in, they click profile and adjust their account preferences | Pass | PRF |

### Alert Requirements Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|011| Goes on user configurations and sets up contact information for alerts to user | Pass | ALERT |
|012| There is an email field available for contacting users in configurations | Pass | ALERT-EMAIL |
|013| Checks if email is sent user to alert user when user count is less than 10 on a camera page | Pass | ALERT-CFG|


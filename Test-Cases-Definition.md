### Main Functionality Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|001| On web interface, all the camera waiting room pages and locates a number next to string "Number of people spotted: " | Pass | PURPOSE, CURRENT |
|002| On web interface, on the camera waiting room pages it looks for data underneath that would have the number of people on that day between certain times and the average number of people displayed | Pass | COMPARE-AVG |
|003| On the web interface, in the graph pages it checks if a graph is present and historical data according to day, week, month trend data is available | Pass | HISTORY-GRAPH |
|004| On web interface, on the camera waiting room pages the number of people spotted on the web page matches a query made to the database at that specific date and time | Pass | QUERY, CAMERA-DEF |

### User Management Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|005| Create a user account on the database and then log in to the website | Pass | ACT-CREATE |
|006| On an already created user, it will change the password for the user and then login to the system | Pass | PWD-CHANGE |
|007| Logs in from a pre-created user account from the database into the web interface | Pass | LOGIN|
|008| While a user is signed in, it will logout a user | Pass | LOGOUT |
|009| While a user is signed in, they access a DMV location and check if there is a people count on all waiting room pages | Pass | PERMISION-GIVE |
|010| While a user is signed in, they click profile and adjust their account preferences | Fail | PRF |

### Alert Requirements Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|011| Goes on user configurations and sets up contact information for alerts to user | Fail | ALERT |
|012| There is an email field available for contacting users in configurations | Fail | ALERT-EMAIL |
|013| Checks if email is sent user to alert user when user count is less than 10 on a camera page | Fail | ALERT-CFG|

### Camera Management Requirements Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|014| When user is logged in, they register a camera and that camera id and location would be sent to the database | Pass | RGSTR-CAMERA |
|015| Goes through a location and checks to see the camera in all locations | Pass | CAMERA_LOC |
|016| Checks all cameras of a location and checks underneath the camera whether the camera is online or offline | Fail | PING |
|017| Checks when a user requests to make a merged graph with all the cameras data in a certain location plotted on a graph by checking all the inputs on the in the graph match each graphs input separately | Fail | COLLIDE|
|018| When a user requests cameras to merge, it would make sure the cameras merged would belong to the user requesting a merge by checking the database for the user's cameras registered | Pass | COLLIDE_PER |
|019| When a user clicks on see details of camera then the data presented should match the data in the database about the camera | Pass | CAMERA-META, CAMERA-OWNER, CAMERA-NAME |
|020| Matches the data of number of people from a page with the http protocol to get data from the camera | Pass | CAMERA-PROTOCOL |
|021| Matches the data of number of people from a page with the http protocol to get data from the camera, parses it into JSON then reads the data accordingly | Pass | CAMERA-FORMAT |

### API Requirements Tests
| Test Case ID | Test Description | Pass/Fail | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|022| Make a successful API call to the system | Pass | API |
|023| Check if requests made with API response is a JSON object | Pass | API-FORMAT |
|024| When user is requesting to access the API through the web interface their credentials they enter should be correct and checks if a successful API call is made by checking "STATUS=OK" | Pass | API-AUTHEN |
|025| Checks if credentials entered results in a successful API call and checks "STATUS=OK" | Pass | API-UNAUTHO|
|026| Makes a REST API call and checks that the query made successfully return a table field "numDetectedObjects" from the database | Pass | API-CURRENT |
|027| Makes a REST API call and checks that the query made with looking by dateTime field in database, it should successfully return a table field "numDetectedObjects" from the database | Pass | API-QUERY |
|028| Makes a REST API call and checks that the query made with looking by period in database, it should successfully return a table field "numDetectedObjects" from the database | Pass | API-AVG |




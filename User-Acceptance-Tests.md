## Scope
These tests are designed to be executed by our client. They compare the requirements that he validated with our implementation of these requirements, and ask the client if our implementation of the requirements met his expectations. As such these tests are subjective, which makes them good for testing the usability of our system. These tests assume that our implementation of the requirements is functional, what is being tested is whether or not the client is happy with the system, not whether or not it works. This way, we can use these tests when delivering the final product to our client and prove that we delivered the features that he expected.

## Technologies Used
These tests are all manual tests to be executed by our client under our supervision.

## Testing Frequency
These tests are to be run by the client only and not by the development team. Since these tests take some time to run and that it is hard to obtain the client's time, these tests will be run only twice, sometimes between the Alpha and the Beta release and upon the delivery of the official release.

## Preconditions
To run these tests, the system should be running and the proper testing data should have been injected inside the database. The Test Data Injection Script can be found at `BackEnd/BackEndServer/Database/jetson_initial_insertion.sql`. All of these tests assume that the user is already signed in unless specified otherwise.

## Test Scenario
To perform the User Acceptance Tests, the client show be asked to perform the steps denoted in the test and then be asked whether or not what he just did satisfies the related requirement

### Main Functionality Tests
| Test Case ID | Test Description | Accepted / Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|001| After selecting the location, then the camera, the user can get a quick overview of the details regarding this camera and the stats it received in the last 30 minutes. | ? | PURPOSE, CURRENT |
|002| After performing the steps in test #001, the user can click on "Camera Statistics" to view statistics about the camera over a longer period of time | ? | HISTORY-GRAPH HISTORY |
|003| After performing the steps in test #002, the user can click on "Custom", which will cause a date period selector to appear. He can then select a date using this selector which will cause the graph displayed to only include stats with timestamps that are between the selected time period. | ? | QUERY |

### User Management Tests
| Test Case ID | Test Description | Accepted / Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|004| When logged in as an administrator, under the "Administrative Functions" dropdown menu, the "Create User Account" option should be visible. When it is clicked, a user creation form should appear. After filling in the data and clicking submit, a user account will be created. | ? | ACT-CREATE |
|005| When logged in as an administrator, under the "Administrative Functions" dropdown menu, the "Create API Key" option should be visible. When it is clicked, a page presenting a single button should appear. When this button is pressed, a page will be returned inside which data about the API Key that was just created will be returned. | ? | APIK-Create |
|006| Under the "Profile" dropdown menu, a "Change Password" option should be visible. When it is clicked, a password modification page should be presented. After filling in the password modification form and pressing submit, the user's password will be modified. The user should then sign out and verify he can log in using the new password. | ? | PWD-CHANGE|
|007| When a user that is not logged in navigates to the web application's address, he should be presented the Sign In page. When he enters his user authentication information and presses submit, he should be directed to the location selection page, indicating he was logged in. | ? | LOGIN|
|008| Under the "Profile" dropdown menu, a "Sign Out" option should be visible. When it is clicked, the user should be signed out and presented the Sign In page. | ? | LOGOUT |
|009| After performing the steps in test #001, the user can click on "Share Camera". He will be presented in a modal that will ask for the username or email address of the person he wishes to share view access to his camera with. After entering a valid username or email address, if that person is in the system, that person will now be able to access information about the camera that was shared. | ? | PERMISION-GIVE |
|010| Under the "Profile" dropdown menu, a "Change Personal Settings" option should be visible. When it is clicked, a user settings modification page should be presented, with the current personal settings pre-filled in. After filling in the form and pressing submit, the user's personal settings will be modified. | ? | PRF |
|011| When a user that is not logged in navigates to the web application's address, he should be presented the Sign In page. He can then select "Forgot your password?", which will present him with a modal where he will be asked to enter his email address. After filling in his email address, an email containing a link to set up a new password will be emailed to him. If he opens his emails and opens the password reset link, he will be presented with a password modification form where he will be asked to enter his new password twice. After doing so, his password will be changed. He should sign out and verify he can sign in using this new password. | ? | PWD-RESET |

### Alert Requirements Tests
| Test Case ID | Test Description | Accepted / Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|011| Goes on user configurations and sets up contact information for alerts to user | Fail | ALERT |
|012| There is an email field available for contacting users in configurations | Fail | ALERT-EMAIL |
|013| Checks if email is sent user to alert user when user count is less than 10 on a camera page | Fail | ALERT-CFG|

### Camera Management Requirements Tests
| Test Case ID | Test Description | Accepted / Rejected | Related Requirement ID |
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
| Test Case ID | Test Description | Accepted / Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|022| Make a successful API call to the system | Pass | API |
|023| Check if requests made with API response is a JSON object | Pass | API-FORMAT |
|024| When user is requesting to access the API through the web interface their credentials they enter should be correct and checks if a successful API call is made by checking "STATUS=OK" | Pass | API-AUTHEN |
|025| Checks if credentials entered results in a successful API call and checks "STATUS=OK" | Pass | API-UNAUTHO|
|026| Makes a REST API call and checks that the query made successfully return a table field "numDetectedObjects" from the database | Pass | API-CURRENT |
|027| Makes a REST API call and checks that the query made with looking by dateTime field in database, it should successfully return a table field "numDetectedObjects" from the database | Pass | API-QUERY |
|028| Makes a REST API call and checks that the query made with looking by period in database, it should successfully return a table field "numDetectedObjects" from the database | Pass | API-AVG |

## Test Run Result
There are X tests in total. Neither of them can be run currently. They can only be run by the client who is not available right now.
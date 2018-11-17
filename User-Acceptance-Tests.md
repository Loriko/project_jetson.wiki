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
| Test Case ID | Test Description | Accepted /Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|001| After selecting the location, then the camera, the user can get a quick overview of the details regarding this camera and the stats it received in the last 30 minutes. | ? | PURPOSE, CURRENT |
|002| After performing the steps in test #001, the user can click on "Camera Statistics" to view statistics about the camera over a longer period of time | ? | HISTORY-GRAPH HISTORY |
|003| After performing the steps in test #002, the user can click on "Custom", which will cause a date period selector to appear. He can then select a date using this selector which will cause the graph displayed to only include stats with timestamps that are between the selected time period. | ? | QUERY |

### User Management Tests
| Test Case ID | Test Description | Accepted /Rejected | Related Requirement ID |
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
| Test Case ID | Test Description | Accepted /Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|012| The user can click on the "My Alerts" option of the navigation bar, which will forward him to a page where all of his currently created alerts are displayed. There, he can click on the alert creation button which will open a modal containing the alert creation form. This form asks him for the camera he wishes to set up the alert, what conditions should cause the alert to be triggered and how he wants to be notified that the alert was triggered. He can then click submit which will add the new alert to the list of existing alerts on the page. He can then click on the edit button next to this alert, which will open the alert editing modal where all the information entered about the alert is pre-filled in. He may modify some information regarding the alert and click submit, which will save the modified information about the alert | ? | ALERT, ALERT-CFG |
|013| After performing the steps in #011 and selecting the alert to notify to user by email, after causing the alert to trigger by appearing on the camera associated with the alert, the user should open his emails. There, he will see that he has received an email telling him that his alert was triggered | ? | ALERT-EMAIL |

### Camera Management Requirements Tests
| Test Case ID | Test Description | Accepted /Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|014| On the navigation bar, a "Register Camera" option should be visible. Clicking that option will redirect the user to the camera registration form. He will then identify the camera he wishes to register by entering the Camera Key he was given to register his camera into the system. He will then fill in all the information on the form and click submit. This will register the camera and he may see it when he goes to the camera selection screen after going to the location selection screen and selecting the location where he located the camera | ? | RGSTR-CAMERA |
|015| On the home screen, every location where the user has a camera is displayed. He can click on any of these locations. Doing so will display a camera selection screen where all the cameras available for that location are displayed. | ? | CAMERA_LOC |
|016| After following the steps described in test #001, the user will be at the camera details screen. There is a field on that screen which lists the last time that a stat was received for that camera. This gives the ping since he can use that time to identify whether that camera is online or offline. | Fail | PING |
|017| When registering a camera on the camera registration form, the user can select to register a camera under the same room as another camera. If he clicks submit, the two cameras will become linked as belonging to the same room. He may then follow the steps described in test #001 to navigate to the "Camera Details" page, where he may see a button which when clicked will direct him to a page where he may see stats about the two cameras on the same graph. | ? | COLLIDE COLLIDE_PER |
|018| After following the steps described in test #001, the user will be at the camera details screen. There, a card will display all the metadata about the camera like its resolution, the brand of the camera, the room where it was installed, the location where it was installed and more. | ? | CAMERA-META CAMERA-NAME |
|019| When a use clicks on "Manage Camera" in the navigation bar, he will be directed to a page where he may modify information about his cameras. Only his own cameras should be displayed there and not the ones to which he only has view access. | ? | CAMERA-OWNER |
|020| When logged in as an administrator, under the "Administrative Functions" dropdown menu, the "Create Camera Key" option should be visible. When it is clicked, a form where a button titled "Create Camera Key" will appear. After clicking that button, a new camera key will be created and the user will be direct to a screen where the created API Key is displayed. | ? | CAMERAK-CREATE |

### Security Requirements Tests
| Test Case ID | Test Description | Accepted /Rejected | Related Requirement ID |
| ---| ---------------------------- | ----- | --------- |
|021| When using any browser (Chrome, Safari, Firefox) and navigation the web application's address, the browser should indicate that it is holding a secure connection to the application's server. | ? | INTR-PRTC |
|022| When presented with a print-out of the information held for every user account inside the database, the password of every single user account should be encrypted. | ? | ENCRYPTION-PWD |
|023| The user should create a camera with one account using the steps described in test #013. He should then sign out and log in as another user. If he selects the location where the camera he just registered was located, he should not be able to spot the newly created camera because he does not have view access to it. | ? | RESTRICT |

## Test Run Result
This test run report was manually prepared in a console-like format so that it matches the look of our other test run reports.

```
Test Results:
test #1 view_30_minute_stats: NOT RUNNABLE
test #2 view_older_period_stats: NOT RUNNABLE
test #3 view_custom_period_stats: NOT RUNNABLE
test #4 create_user: OK
test #5 create_api_key: OK
test #6 change_password: OK
test #7 sign_in: OK
test #8 sign_out: OK
test #9 share_camera: NOT RUNNABLE
test #10 change_personal_settings: OK
test #11 password_reset: NOT RUNNABLE
test #12 setup_alert: OK
test #13 email_alert: NOT RUNNABLE
test #14 register_camera: NOT RUNNABLE
test #15 view_cameras_for_location: OK
test #16 view_ping: NOT RUNNABLE
test #17 view_same_room_cameras: NOT RUNNABLE
test #18 view_camera_information: OK
test #19 view_owned_cameras: OK
test #20 create_camera_key: NOT RUNNABLE
test #21 secure_connection: NOT RUNNABLE
test #22 encrypted_password: OK
test #23 restrict_camera_access: NOT RUNNABLE
test #24 view_per_second_frame: NOT RUNNABLE
```
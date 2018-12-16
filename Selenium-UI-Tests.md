## Scope
The purpose of these tests is to verify in an automated way that changes made to the source code will not break the interactions between the user interface, the web server and the database. These tests are mainly testing the user interface.

These tests will focus on the user interface of the system and how it allows the user to perform certain actions and how it blocks unwanted interactions. We will use Selenium and Mocha to navigate the user interface and  verify that whatever is displayed on the user interface matches what data is present inside the database and that the data was correctly routed and transformed all the way through the web server to the user interface.

## Technologies Used
We are using the Selenium-Mocha framework to automate these tests when possible as time allows. These technologies allow the automated navigation of a web user interface. The tests themselves are written in Javascript and run on Node JS.

## Testing Frequency
Every time there is to be a release, these tests should be run on the release branch to validate whether that release branch should be officially released. Moreover, these tests should be integrated to the Travis CI build routine and be used to judge the quality of a branch which is to be merged inside the master branch. In the meantime, these tests are to be manually booted () every time a branch is to be merged inside the master branch.

## Prerequisites
To run these tests, the system should be running and the proper testing data should have been injected inside the database. The Test Data Injection Script can be found at `BackEnd/BackEndServer/Database/jetson_initial_insertion.sql`.

Install Node.js then after installation run the following:
* `npm install mocha`
* `npm install chai`
* `npm install selenium-webdriver`
* `npm install selenium-webdriver/chrome`

## Test Scenarios
| Test # | Test Description | Implemented |
| --- | --- | --- |
| 1 | Successfully authenticates a registered user in the database | Yes |
| 2 | Checks if values on the home page are loaded properly and checks if the locations shown on home page match the ones in the database | Yes |
| 3 | Goes to location's cameras available and checks if the cameras displayed on the page belong to the current user signed in from the database | Yes |
| 4 | Goes to a specific camera to check if the information of the camera is displayed on webpage and matches the values from the database | Yes |
| 5 | Goes to a camera's statistics and trends page to see if the page and values on the page displayed match those of the database | Yes |
| 6 | Checks the data of the graphs displayed of a camera to see if they match the values from the database | Yes |
| 7 | Goes to user's 'Manage Cameras' page to check if the displayed cameras belong to the current user signed in, from the database | Yes |
| 8 | Check to see if a user can successfully edit their camera information that belongs to them | Yes |
| 9 | Check to see if a user can successfully add a camera to their camera page only if the administration provided a camera key to them | Yes |
| 10 | Go to camera alert page to see if there should be alerts set up for the current user signed in by checking the database | Yes |
| 11 | Check if creating an alert is successful | Yes |
| 12 | Check if creating an alert results in user getting a notification or email (Depending on the method user chooses) | Yes |
| 13 | Check notifications tab in the navigation bar to see if notifications of current user match database values of notifications | Yes |
| 14 | Check profile tab to see if there is a modify personal settings button and a sign out button | Yes |
| 15 | Check if modifying user's personal settings is done successfully | Yes |
| 16 | After creating alert, check if user can edit the settings of the alert created | Yes |
| 17 | After creating alert, check if user can delete the alert successfully | Yes |
| 18 | Sign out from current user session | Yes |
## Test Run Report
```
Sanity
    ✓ Login (450ms)
    ✓ Locations all visible (156ms)
    ✓ Check camera rooms in location (188ms)
    ✓ Check camera info page (737ms)
    ✓ Check Graph page (342ms)
    ✓ Check if user can view all graphs (333ms)
    ✓ Users camera shown on manage camera page (1179ms)
    ✓ Check if user can edit camera information (269ms)
    ✓ Check if user can successfully add camera (1774ms)
    ✓ Check manage locations (165ms)
    ✓ Locations in manage locations
    ✓ Open Notifications (153ms)
    ✓ Go to Alert page (204ms)
    ✓ Check alerts (372ms)
    ✓ Check create alert (1953ms)
    ✓ Check profile dropdown (2117ms)
    ✓ Check open modify Personal settings (2198ms)
    ✓ Sign out (2209ms)


  18 passing (17s)
```
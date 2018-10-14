## Scope
The purpose of these tests is to verify in an automated way that changes made to the source code will not break the interactions between the user interface, the web server and the database. These are regression tests.

These tests will focus on the user interface of the system and how it allows the user to perform certain actions and how it blocks unwanted interactions. We will use Selenium and Mocha to verify that whatever is displayed on the 

These tests also lightly cover how the system supports the usability requirements since the client will be required to perform these tests at the end thus proving that our system is easy enough to use for our client

## Technologies Used
These tests are worded in such a way that anyone with the test script could manually perform them.

We are using the Selenium-Mocha framework to automate these tests when possible as time allows. These technologies allow the automated navigation of a web user interface. The tests themselves are written in Javascript and run on Node JS.

## Testing Frequency
Every time there is to be a release, these tests should be run on the release branch to validate whether that release branch should be officially released. Moreover, these tests should be ran by the client when the project is to be handed off to him at the end to make him accept that the system meets all of this functional requirements (**User Acceptance Testing**).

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
| 6 | Checks the data of the graphs displayed of a camera to see if they match the values from the database | No |
| 7 | Goes to user's 'Manage Cameras' page to check if the displayed cameras belong to the current user signed in, from the database | Yes |
| 8 | Check to see if a user can successfully edit their camera information that belongs to them | No |
| 9 | Check to see if a user can successfully add a camera to their camera page only if the administration provided a camera key to them | No |
| 10 | Go to camera alert page to see if there should be alerts set up for the current user signed in by checking the database | Yes |
| 11 | Check if creating an alert is successful | No |
| 12 | Check if creating an alert results in user getting a notification or email (Depending on the method user chooses) | No |
| 13 | Check notifications tab in the navigation bar to see if notifications of current user match database values of notifications | No |
| 14 | Check profile tab to see if there is a modify personal settings button and a sign out button | Yes |
| 15 | Check if modifying user's personal settings is done successfully | No |
| 16 | Sign out from current user session | Yes |
## Test Run Report
![Example of Sanity test run report](https://i.imgur.com/MZURzZZ.png)
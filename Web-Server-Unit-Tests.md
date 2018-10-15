## Scope
In our system, unit tests are only conducted at on our "Services" to the test the logic inside the service methods independently from its interactions with the database. Because we keep all application and business logic away from the controllers and tuck it away inside the services, no unit tests are conducted on controller methods.

These tests will identify bugs that are self-contained within the same method, but will not be able to identify issues with how multiple methods in our system are interacting.

## Technologies Used
We use the NUnit NuGet package which takes care of preparing our "test run" report and building test fixtures before the tests and tearing them down after the tests.

We use the NMock NuGet package to mock the state of the database when a test is being conducted and return a pre-prepared object when our "DatabaseQueryService" is requested to perform a certain query.

All unit tests are written in C#.

## Testing Frequency
Since these are the most automatable tests in our system, they are ran using TravisCI every time a commit is pushed to a remote branch on a build server. Any issue found with these tests will block the merging of that remote branch into master.

## Prerequisites
Have a development environment set up for the Web Server.

## Test Scenarios

Currently testing the web services for our project. 

| Scenario Number | Scenario under test | Implemented |
| --- | ---| --- |
| 1 | Selecting a camera and retrieving the information related to that camera | Yes |
| 2 | Creating a new camera | No |
| 3 | Deleting a camera | No |
| 4 | Modify camera details | No |
| 5 | Get graph statistics of a camera within a date time range | Yes |
| 6 | Retrieve all locations associated with a user | Yes |
| 7 | Create a new location | No|
| 8 | Modify a location | No |
| 9 | Delete a location | No |
| 10 | New notification when alert condition is met | No |
| 11 | Create an alert | No |
| 12 | Modify an alert | No |
| 13 | Delete an alert | No |
| 14 | Retrieve all alerts for a user | Yes |
| 15 | Authenticate user using username and password | Yes |
| 16 | Change user profile | No |



## Test Run Report

```
NUnit3TestExecutor converted 16 of 16 NUnit test cases
Failed   createAlertTest
Failed   deleteAnAlertTest
Failed   modifyExistingAlertTest
Failed   createNewCameraTest
Failed   deleteCameraTest
Failed   editCameraTest
Failed   createNewLocationTest
Failed   deleteLocation
Failed   modifyExistingLocationTest
Failed   getNotificationWhenAlertConditionIsMetTest
Failed   modifyUserDetailsTest

NUnit Adapter 3.10.0.21: Test execution complete

Total tests: 16. Passed: 5. Failed: 11. Skipped: 0.

```


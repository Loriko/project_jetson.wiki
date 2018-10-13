## Scope
The purpose of these tests is to ensure that the system satisfies all of the users functional requirements and that all of his use cases can be accomplished using our system.

These tests will focus on the user interface of the system and how it allows the user to perform certain actions and how it blocks unwanted interactions.

These tests also lightly cover how the system supports the usability requirements since the client will be required to perform these tests at the end thus proving that our system is easy enough to use for our client

## Technologies Used
These tests are worded in such a way that anyone with the test script could manually perform them.

With that said we are using the Selenium framework to automate these tests when possible as time allows. Tests with a Selenium implementation have been specially identified, manual implementation is to be expected otherwise.

## Testing Frequency
Every time there is to be a release, these tests should be run on the release branch to validate whether that release branch should be officially released. Moreover, these tests should be ran by the client when the project is to be handed off to him at the end to make him accept that the system meets all of this functional requirements (**User Acceptance Testing**).

## Prerequisites
To run these tests, the system should be running and the proper testing data should have been injected inside the database. The Test Data Injection Script can be found at `BackEnd/BackEndServer/Database/jetson_initial_insertion.sql`.

## Test Scenarios

## Test Run Report

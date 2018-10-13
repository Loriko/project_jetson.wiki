## Scope
The system offers a REST API which it uses to receive stats identifying how many people are present in a particular video frame from multiple Image Recognition Systems.

The purpose of these tests is to verify the system will react properly to the different formats and properties of the data messages that could be presented to its "stats reception" REST endpoint. The only thing these tests check for is that the correct Http response code is returned for a certain Http request. In other words, it only worries about whether data messages that should be accepted get accepted and data messages that should be declined get declined. Data message here means the body content of a POST request reporting what are the stats regarding certain frames.

These tests do not worry about performance and scalability, that is the Performance and Scalability testing suite's job.

## Technologies Used
These tests are built using the Postman format for representing Http requests. Postman offers a way to run multiple Http requests consecutively and document the result of running all of these Http requests. We are using this functionality to build our test run report.

## Testing Frequency
These tests should be run before every release and after every change vaguely related to the REST API.

## Preconditions
The system should be up and running before and while running the tests and should be available through the network from where the Http Requests are to be sent from.

## Test Scenarios

## Test Run Report
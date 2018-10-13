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
There are no prerequisites for these tests, other than having the proper development environment set up for the Web Server.

## Test Scenarios

## Test Run Report
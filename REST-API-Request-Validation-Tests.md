## Scope
The system offers a REST API which it uses to receive stats identifying how many people are present in a particular video frame from multiple Image Recognition Systems.

The purpose of these tests is to verify the system will react properly to the different formats and properties of the data messages that could be presented to its "stats reception" REST endpoint. The only thing these tests check for is that the correct Http response code is returned for a certain Http request. In other words, it only worries about whether data messages that should be accepted get accepted and data messages that should be declined get declined. Data message here means the body content of a POST request reporting what are the stats regarding certain frames.

These tests do not worry about performance and scalability, that is the Performance and Scalability testing suite's job.

## Technologies Used
These tests are built using the Postman format for representing Http requests. Postman offers a way to run multiple Http requests consecutively and document the result of running all of these Http requests. We are using this functionality to build our test run report.

## Testing Frequency
These tests should be run before every release and after every change vaguely related to the REST API.

## Preconditions
1. The system should be up and running before and while running the tests and should be available through the network from where the Http Requests are to be sent from.
2. Postman must be installed and running and the Postman Collection (https://github.com/Loriko/project_jetson/blob/Milestone4_API_Postman_Tests/Testing/API%20Postman%20Tests/Postman%20Tests/API_DataReceival_Tests.postman_collection.json) must be imported for use.
3. The MySQL Database must have three valid cameras with the following camera keys (within quotes): "AFRJNILIJHRU", "HGTIBNERMESD" and "EPOVHTRKMQZU".
4. An invalid camera key must be used in certain tests, meaning that a string value that is not in the MySQL database as a camera_key attribute should be used.
5. A user with id=1 must be in the database.

6. A salted and hashed API Key with the following attributes must be in the database:
	6.1. user_id: **1**
	6.2. api_key: **91C6236CC7EFCE5A419AAD80A673A295**
	6.3. salt: **O98Qpv2QUGeRy**
7. The tests must use the plain text version of the API Key: **IfpAF92lLGjU2PUUe3EicFSM513K0zDMVRi5SFwBhfF**

## How To Run?
0. Visual Studio must be installed with all dependencies for the BackEnd application to run. 
1. Install Postman: https://www.getpostman.com/
2. Launch Postman
3. Open the Project Jetson Backend: "...\GitHub\project_jetson\BackEnd\BackEnd.sln"
4. Click the Debug/Play button in Visual Studio.
5. File -> Import
6. Navigate to: "...\GitHub\project_jetson\Testing\API Postman Tests\Postman Tests"
7. Select "API_DataReceival_Tests.postman_collection.json" and click open.
8. Hover on the "API_DataReceival_Tests" collection.
9. Click the Play button that appears.
10. Click the Run button that appears.
11. The Collection Runner will open the collection of tests.
12. Click "Run API_DataRece..."

## Test Scenarios

| Postman Collection Test # | Scenario Under Test | Http Response Expected |
| --- | --- | --- |
| 1 | Multiple cameras with multiple *PerSecondStat* objects transmitted per camera. | 200 OK |
| 2 | Invalid *DateTime* attribute of one of the *PerSecondStat* objects. | 400 Bad Request |
| 3 | Invalid *CameraKey* attribute of one of the *PerSecondStat* objects. | 400 Bad Request | 
| 4 | Invalid *NumTrackedPeople* attribute of one of the *PerSecondStat* objects. |  400 Bad Request |
| 5 | All four attributes of the *PerSecondStat* object are invalid across three different instances (one *PerSecondStat* object has errors with two of its attributes). | 400 Bad Request |
| 6 | Valid *RealTimeStats* attribute, but invalid *API_Key* attribute for the *DataMessage* object. | 401 Unauthorized |

## Test Run Report

Right-Click, Open in New Tab to view enlarged version of image.

![Postman Run Report](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/test%20results/Postman_Collection_Test_Results.png)

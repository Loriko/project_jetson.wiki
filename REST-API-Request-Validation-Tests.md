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

## Test Scenarios

| Postman Collection Test # | Scenario Under Test | Http Response Expected |
| --- | --- | --- |
| 1 | Multiple cameras with multiple *PerSecondStat* objects transmitted per camera. | 200 OK |
| 2 | Invalid *DateTime* attribute of one of the *PerSecondStat* objects. | 4xx CLIENT ERROR |
| 3 | Invalid *CameraKey* attribute of one of the *PerSecondStat* objects. | 4xx CLIENT ERROR | 
| 4 | Invalid *NumTrackedPeople* attribute of one of the *PerSecondStat* objects. |  4xx CLIENT ERROR |
| 5 | All four attributes of the *PerSecondStat* object are invalid across three different instances (one *PerSecondStat* object has errors with two of its attributes). | 4xx CLIENT ERROR |
| 6 | Valid *RealTimeStats* attribute, but invalid *API_Key* attribute for the *DataMessage* object. | 4xx CLIENT ERROR |

## Test Run Report

These tests are run manually in Postman and tests 1 to 5 are expected to fail due to the fact that a test API Key (prerequisite 5) has not been setup.

```
REST API Validation Tests
----------------------------------------------------------------------
Postman Test 1
Test Result: FAIL
HTTP Response: Status: 401 Unauthorized Time: 57 ms Size: 286 B

Postman Test 2
Test Result: FAIL
HTTP Response: Status: 401 Unauthorized Time: 44 ms Size: 286 B

Postman Test 3
Test Result: FAIL
HTTP Response: Status: 401 Unauthorized Time: 39 ms Size: 286 B

Postman Test 4
Test Result: FAIL
HTTP Response: Status: 401 Unauthorized Time: 40 ms Size: 286 B

Postman Test 5
Test Result: FAIL
HTTP Response: Status: 401 Unauthorized Time: 39 ms Size: 286 B

Postman Test 6
Test Result: PASS
HTTP Response: Status: 401 Unauthorized Time: 45 ms Size: 286 B

----------------------------------------------------------------------
Ran 6 tests

5 FAIL
1 PASS
```
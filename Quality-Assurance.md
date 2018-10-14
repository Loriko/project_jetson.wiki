## Quality Assurance Strategy
Our quality assurance process must ensure that both our functional and non functional requirements are met.

### Functional Requirements Strategy

The functional requirements of our project can be found on our [Requirements Page](https://github.com/Loriko/project_jetson/wiki/Project-Requirements#functional-requirements).

These requirements are covered with our **User Acceptance Tests** and our **Image Recognition System Integration Tests**.

### Non-Functional Requirements Strategy

The non-functional requirements of our project can be found on our [Requirements Page](https://github.com/Loriko/project_jetson/wiki/Project-Requirements#functional-requirements).

They are divided within 4 groups:
* Usability requirements
* Scalability requirements
* Security requirements
* Maintainability requirements

The Scalability requirements are covered with our **REST API Performance and Scalability Tests**.

The Usability requirements are covered with our **User Acceptance Tests**.

The Security requirements are covered with our **User Acceptance Tests**.

The Maintainability requirements are covered with our **Web Server Unit Tests** and our **REST API Request Validation Tests**.

## Formal Releases

### Release Alpha (ver 0.5-alpha)
The Alpha Version was released on October 13 2018. It marks the point in our system where all the major functionalities are complete and that we have a **fully-integrated system** no longer dependant on stubbing the Image Recognition Systems that feed stats to the system.

The requirements that this release does not meet are documented here: http://google.com.
The main features that it lacks are:
1. The functionality to let a user share "view access" to a camera he registered himself with another user
2. The functionality to let a user sending himself a password reset email which will allow him to reset his password (Nice to have)
3. The functionality to let a user modify his password (Nice to have)
4. The functionality to let the system admin create a new user account
5. The functionality to let the system admin create a new api key
6. The functionality to let the system admin create a new camera key
7. The functionality to identify two cameras as belonging to the same room and viewing a graph containing the two cameras' aggregated stats (Nice to have)
8. The Image Recognition System should send a picture every hour of the last frame that it processed.

#### Quality Assurance Report

Here is the complete Quality Assurance Report of all the tests we are conducting on the system. This is essentially the Test Run Report of each type of testing we are conducting on the system concatenated together.

```
REST API Scalability and Performance Tests
----------------------------------------------------------------------
 test_10_cameras_in_parallel_100ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.064570)s
 test_10_cameras_in_parallel_10ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.043308)s
 test_15_cameras_in_parallel_100ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.107435)s
 test_15_cameras_in_parallel_10ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.067981)s
 test_1_camera_100ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.014752)s
 test_1_camera_10ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.024400)s
 test_20_cameras_in_parallel_100ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.127368)s
 test_20_cameras_in_parallel_10ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.139122)s
 test_25_cameras_in_parallel_100ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.161456)s
 test_25_cameras_in_parallel_10ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.147503)s
 test_5_cameras_in_parallel_100ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.098008)s
 test_5_cameras_in_parallel_10ms_delay (__main__.RandomBasedCameraEmulatorTests) ... OK (35.023473)s

----------------------------------------------------------------------
Ran 12 tests in 421.022s

OK

Image Recognition System Integration Tests
----------------------------------------------------------------------
Test Parameters:
image_recognition_system_input_type = "MP4 file"
image_recognition_system_input_value = "waiting_room_2018_09_09_footage.mp4"

Test Results:
test #1 logs_match_between_stats_sender_and_receiver: OK
test #2 last_updated_received_on_timestamp_updated: OK
test #3 last_amount_spotted_count_updated: OK
test #4 activity_in_last_30_minutes_graph_updated: OK
test #5 past_year_graph_updated: OK
test #6 past_month_graph_updated: OK
test #7 past_week_graph_updated: OK
test #8 past_day_graph_updated: OK
test #9 reachable_trigger_conditions_alerts_triggered: OK
test #10 not_reachable_trigger_conditions_alerts_not_triggered: OK
test #11 disabled_alerts_not_triggered: OK
test #12 triggering_stat_in_alert_email_match_sent_stat: OK
test #13 triggering_stat_in_notification_match_sent_stat: OK

----------------------------------------------------------------------
Ran 13 tests

OK
```

**Quality Assurance Report by Types of Tests Conducted**

| Test Suite | Testing Type | Number of Tests Planned | Number of Tests Implemented | Number of Tests Passing |
|-|-|-|-|-|
| UI Selenium Tests | Regression Testing | 30 | 10 | 8 |
| REST API Performance and Scalability Tests | Load Testing | 12 | 12 | 12 |
| REST API Request Validation Tests | Functional Testing | 6 | 6 | 6 |
| Web Server Unit Tests | Unit Testing | ? | ? | ? |
| Image Recognition System Integration Tests | Integration Testing | 13 | 13 | 13 |


**Defect Identification Report**

| Issue # | Bug Description | Severity (1-5) | Fixed? | To Be Fixed For Next Version? |
|-|-|-|-|-|
| 30 | Location creation causes page refresh | 3 | No | Yes |
| 30 | Location creation causes page refresh | 3 | No | Yes |

For this release, X bugs were identified. Out of those bugs, Y were fixed, but X-Y remain.

### Release Beta (ver 0.8-beta)
The Beta Version will be released on November 16 2018 or before. The beta release should include every feature promised to the client, meaning it will meet the requirements that the alpha release didn't meet documented here http://google.com.

In terms of quality assurance, this release may still contain bugs, but these should have been clearly identified by the now mature testing process and well-tracked in our defect tracking system.

### Official Release (ver 1.0)
The Official Release will be released on December 7 2018 or before. The official release aims to be free of all bugs. From the beta version onwards all features should have been implemented, meaning that the time between the beta release and the official release should all be spent perfecting our quality assurance process, identifying every bug and fixing it.

This is the version that will be handed off to the client. Any bug that somehow did not get fixed will have to be clearly documented and communicated to the client.
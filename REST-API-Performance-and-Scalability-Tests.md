## Scope
The Web Server must always be listening at a certain endpoint for data messages containing the stats recorded by the camera. These are sent by the Jetson boards charged with performing Image Recognition on the cameras. Since the cameras will be running **7 days a week 24 hours a day**, the server must be **performant** enough to handle the stress caused on the endpoint by a camera sending stats extremely frequently to the server. Though the client will not have many cameras he will use with the system at first, the system must also be scalable such that many cameras can be integrated with the system without affecting the ability of the server to accept stats sent by all the cameras.

These tests ensure that our REST API possesses these two attributes. There is only one REST endpoint absolutely vital to our system and that is the one we are stressing with these tests.

## Technologies Used
These tests were built using our own custom Python API Performance and Scalability test library. It can be found in the repository under the `Testing/API Performance Test` directory.
The tests we are performance are wrapped inside Python unit tests so that we can run them as well would run unit tests and obtain a nice error report at the end. We also use the "pyunitreport" python package to obtain a better looking report at the end since the default Python one leaves to be desired.

## Prerequisites
For these tests to run correctly, the following is required:
1. The Web Server must be up and running.
2. The Web Server's database must contain at least 25 cameras which the test library may send stats under.
3. The Web Server's database must contain an API_Key that the Test Library can use.
4. The Test Library's config file must contain a reference to the address (including port) where the Web Server is listening on.
5. The Test Library's config file must contain an API Key it can use to send stats.
6. The Test Library's config file must contain at least 25 valid Camera Keys it can use to send stats under.
7. The Web Server must be "networkly" reachable from where the Test Library is set up.

## Testing Frequency
These tests should be run before every release and after every change vaguely related to the REST API.

## Tests Conducted
The basic idea behind these tests is to generate artificial traffic at a certain frequency on the endpoint using random based camera emulators, and ensure the correct response is produced by the web server for each stat. We keep track of how many stats were sent and how many were correctly answered by the web server to establish an error rate for each emulated camera. The test passes or fails depending on whether any camera used for the test has an error rate higher than the permitted threshold.


The permitted error threshold is set to **0.03** for now. The reason for this pick is that while the server must be able to handle a great number of data messages, there is some room for error when it comes to receiving stats since there is a lot of **overlap** between the stats. Meaning that stats that are half a second appart are analyzing an image which is basically the same as the one previously since the people on the video footage probably have not moved very much.


The tests are organized into two groups depending on the frequency with which stats are sent. The tests within a same group differ by how many cameras are ran simultaneously.

The tests are:

* For a delay between consecutive stats of **100 MS**, spin up X cameras, let them run for **30 seconds** and verify that every camera's POST requests are answered with an error rate less than **0.03**
  * spin up 1 camera
  * spin up 5 cameras
  * spin up 10 cameras
  * spin up 15 cameras
  * spin up 20 cameras
  * spin up 25 cameras

* For a delay between consecutive stats of **10 MS**, spin up X cameras, let them run for **30 seconds** and verify that every camera's POST requests are answered with an error rate less than **0.03**
  * spin up 1 camera
  * spin up 5 cameras
  * spin up 10 cameras
  * spin up 15 cameras
  * spin up 20 cameras
  * spin up 25 cameras

## Test Run Report
Here is the test run report for the last time this test was conducted:

```
Running tests... 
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
```
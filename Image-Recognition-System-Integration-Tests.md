## Scope
These tests target the interaction between our web server and the Image Recognition Systems that must report the output of their image processing.

More specifically, these tests ensure that our system is capable of maintaining a very "accurate" connection between the image recognition system and the web server.

This means that if the recognition system reports X stats to the web server, the web server must have received these X stats and must have translated the information they contain into its own data format accurately.

## Technologies Used
These tests are ran manually. We use the logs of the "jetson_stats_sender" package installed on the image recognition system to identify what stats were actually sent to the web server. We then do a full system checkup of the rest of the system to ensure that the stats were correctly received and that they impacted the web interface and the alert monitoring system in that way that they should have.

To create the logs on the "jetson_stats_sender" package, we used the default Python logging library.

## Testing Frequency
These tests are all manually and thus time consuming. Therefore they should only be run before a release to ensure that all the components were integrated properly and identify and fix any potential defects in the integration.

## Preconditions
The following conditions should be met before starting the integration tests sequence:
1. The web server should be up and running.
2. The image recognition system should hold a reference to the location where the web server is running and be able to reach it through the network from its location
3. The image recognition system should hold a reference to its own "camera key" and hold it inside the correct section of its config file. This camera key should be a valid one.
4. The web server's database should have an entry inside its "camera" table for the "camera key" held by the image recognition system.
5. The image recognition system should hold a reference to an "api key" and hold it inside the correct section of its config file. This api key should be a valid one.
6. The web server's database should have an entry inside its "api_key" table for the "api key" held by the image recognition system.
7. An MP4 which presents a video of various people walking in front of a camera should be present inside the image recognition system and a reference to this file should be held inside the correct section of the image recognition system's config file.
8. The person going the testing process should have the credentials to an account with which the view access to the test camera has been shared.


## Test Scenarios
The idea behind the tests is to boot the image recognition system with one of its three input types and go through a review of the web server to ensure that all of the stats sent by the Image Recognition System have been received.

As a reminder, the three input types to the image recognition system are:
* MP4 Video
* RTSP Stream Location
* USB camera identifier

For the alpha release, we are using an **MP4 video** as our test input, but tests for our final release should be using an RTSP Stream Location as the test input.

By looking through the logs of the image recognition system, we can identify what stats have been sent. We can check that the sent stats have been correctly integrated in our system by performing the following checks:

1. Data Receival API logs should have a stat to indicate the reception of every single stat that was indicated as acknowledged by the "jetson_stats_sender" logs.
2. "Last Update Received On" value on the "Camera Information" page should be updated to match the timestamp of the last stat recorded as sent in the stats sender logs.
3. "Last amount spotted" value on the "Camera Information" page should be updated to match the the person count of the last stat recorded as sent in the stats sender logs.
4. "Activity in the last 30 minutes" graph on the "Camera Information" page should contain all the stats recorded in the "jetson_stats_sender" logs for who the timestamp is within 30 minutes of the last refreshed time of the page.
5. "Past Year" graph on the "Camera Statistics" page should contain all the stats recorded in the "jetson_stats_sender" logs for who the timestamp is within 1 year of the last refreshed time of the page (in practice this means every stat).
6. "Past Month" graph on the "Camera Statistics" page should contain all the stats recorded in the "jetson_stats_sender" logs for who the timestamp is within 1 month of the last refreshed time of the page (in practice this means every stat).
7. "Past Week" graph on the "Camera Statistics" page should contain all the stats recorded in the "jetson_stats_sender" logs for who the timestamp is within 1 week of the last refreshed time of the page (in practice this means every stat).
8. "Past Day" graph on the "Camera Statistics" page should contain all the stats recorded in the "jetson_stats_sender" logs for who the timestamp is within 1 day of the last refreshed time of the page (in practice this means every stat).
9. The alerts designed to have reachable trigger conditions that were set up against the test camera should have been triggered if any stat recorded in the "jetson_stats_sender" logs meet its trigger conditions. The alert set up to contact its user by email should have sent an email to the user's email address. The alert set up to contact its user via notification should have created a notification which should be visible at the top bar of the user interface.
10. The alert designed to have unreachable trigger conditions that was set up against the test camera should not have been triggered if any stat recorded in the "jetson_stats_sender" logs do not meet its trigger conditions.
11. The alert that was disabled prior to the test starting should not have been triggered under any circumstance.
12. The triggering stat details of the alert triggered notification email (that was sent if test #9 succeeded) should match the details of the associated stat in the "jetson_stats_sender" logs.
13. The triggering stat details listed on the "Notification Details" page of the notification (that was created if test #9 succeeded) match the details of the associated stat in the "jetson_stats_sender" logs.

## Test Run Report
This test run report was manually prepared in a console-like format so that it matches the look of our other test run reports.

```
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
```
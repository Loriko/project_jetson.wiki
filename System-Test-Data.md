## Purpose of Page
On this page will be indicated what data will be used to verify the correct functioning of the system.

## Test Data Definition

The system we are building is a platform that receives people sighting data from the cameras installed by its users and helps the users visualize their data.

It follows that the Test Data of our system refers to video footage showing the entry and exit of people in and out of a room.

However, in the earlier phases of development, the program able to extract people sighting statistics out of video footage will not yet be complete. This means that in the early phases of development, the test data will consist of pre-made people sighting statistics that mock the passage in and out of a room. This data will be prepared in JSON format so that it may be read by the system easily.

## "Test Data" Acquisition

No test data is to be provided by the client. What will be provided by the client is an algorithm that takes as input a stream of video frames (images), identifies the locations of the people present in the video frame and returns an array of "bounded boxes" (objects identifying the location of a person in the video frame).

The test data that we will use to test our system will be created by the team members of this project. Every test conducted for the system will be made from the point of view of "Department of Motor Vehicles" employees and clients that wish to use our system to visualize the activity level of DMV centers either in real-time or in the past (more details on the scenario in our Critical Scenarios page).

At first, our test data will be generated with a python script generating random values for the people sighting statistics. The success criteria of our system will be whether or not this data can get routed from the mock embedded system all the way to the users browsers and if this data can be properly used for the forms and graphs we use to show this data to the users in their browsers.

We will then move on to using our python script to generate a stream of arrays of bounded boxes so that we can be closer to the type of data we will actually be getting from the client's algorithm.

Finally, when we have the image recognition algorithm from the client, we will setup a camera in a room that is connected to our system and have people walk in and out of this cameras view. We will then have to make sure that the people sighting statistics shown for certain times in the web interface of the system for this camera corresponds to the amount of people that were present in front of the camera at this specific time.
## Purpose of page
This page will be used to illustrate the key scenario that our users will use our system for.

## Storyboard of key scenario
This storyboard pretends that we have cameras set up at various DMVs and will be using them to present the functionality of the system at the end of the year. Most likely, this will not happen. We will instead use a room made available by the University of Ottawa to install our cameras. However, the functionality of the system remains the same.


The following images describe how the cameras will be installed in vague details:


![](https://img-9gag-fun.9cache.com/photo/ax121OW_700b.jpg)
![](https://i.imgur.com/Stv68zc.png)

## Interface Mockups

The following mockups describe how a user would interact with the system's web interface.

### Sign In
![](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/amvStoryboard/amvStoryBoardStep1.png)
### Location Selection
![Imgur](https://i.imgur.com/cKNCti9.png)
### Camera Selection
![Imgur](https://i.imgur.com/KeHKEHT.png)
### Most Recently Updated Camera Information
![Imgur](https://i.imgur.com/qayptX6.png)

The picture shown in this mockup is not meant to be a recently updated picture captured by the camera but a sample picture taken randomly to show for each camera what area is monitored.
### Camera History
![Imgur](https://i.imgur.com/D9GeDXi.png)
### Camera Registration
![Imgur](https://i.imgur.com/fnzLquu.png)
### Location Creation
![Imgur](https://i.imgur.com/vsxrhv5.png)
### Camera Registration Successful
![Imgur](https://i.imgur.com/oCRhIap.png)

## Explanation of storyboard
We are very unsure of the actual demonstration that will be made in the end because our demo is based entirely off the information that the professor will provide us. The system is made to recognize humans and count how many of them are present in the footage captured by the camera.


From the first image shown above, we can see customers lining up for a DMV. It is assumed that customers for the DMV are lining up outside. 
Our system is setup on the top right corner of the building for the DMV. The system recognizes that there are currently 7 humans standing outside the DMV. The system recognizes and counts all the humans lined up in real-time. It also estimates the wait time using this count.

The second image shows that the system is constantly updated about the footage captured by the camera.

## Explanation of Mockups

The mockups describe in little details the web interface we are building to allow our customers to register their cameras against the system and to allow them to view the data their cameras are collecting. This data only consists of the number of people captured by the camera for now.

The web interface will need to be drastically improved to be both more pleasant and usable. What is most important about the mockups is the flow of actions that need to be performed to perform a common task. 

Here is a description of how some uses cases which will make use of the screens represented by the mockups:

### View recent camera data use case
1. User enters his authentication information and signs in (*Sign In* mockup)
2. User selects the location in which the camera he wishes to visualize is located (*Location Selection* mockup)
3. User is presented with the cameras installed at this location and selects the one he is interested in (*Camera Selection* mockup)
4. User is presented with the most recent data collected by the camera (*Most Recently Updated Camera Information* mockup)

### View Camera History Graphs use case
1. Include **View recent camera data use case**
2. User clicks on the "View statistics and trends over past data" button
3. User is presented with a selection of graphs showing him the data collected over time by the camera in an illustrative manner (*Camera History* mockup)

### Register Camera use case
1. User clicks on "Register Camera" in the top navigation bar and is presented with the camera registration form (any mockup where the top navigation bar is present)
2. User enters the information identifying the camera and selects the location in which the camera is located (*Camera Registration* mockup)
3. System returns the camera id and the camera passphrase which the user will have to use to send data from his camera to the system (*Camera Registration Successful* mockup)

Alternatives:
* Step 2.1. If the location for the camera has not yet been created, then the user clicks on the "Create a location" button (*Camera Registration* mockup)
* Step 2.2. The user enters the new location's information and clicks create. This creates the new location and returns the user to the Camera Registration screen, where the new location is available for selection in the Camera Location field. (*Location Creation* mockup)
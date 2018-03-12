## Purpose of page
This page keeps track of the main actors interacting with our system and what these interactions are.

## Use case diagram
![Use case diagram](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/useCaseDiagram.png)

## Description of actors

**Customer:** The main user of our system. Refers to anyone who is interested in viewing the image data we have captured. There are two classes of customer planned right now, one that has the permission to see the actual images that the system has processed to extract information from and one which does not.

**Administrator:** Special user with user administration privileges. Can do everything a standard user does on top of his special powers. With that said, it is unknown right now whether this type of user would have access to data from every single camera associated with the system or only certain cameras to which he is granted access.


**Third Party System:** Any system querying information from our system through the planned REST API. If a some system not developed by us wishes to show information captured by one of the cameras integrated with our system on his own user interface, he can do so by querying the REST API to get the data and then show it on his own terms.

**Camera System:** Any system that captures camera footage, analyses the footage using image recognition techniques and sends the data to our central server.

**Central Server:** The computer on which the back end runs that will receive all kinds of camera data from various camera systems. Not an actor but listed on the use case diagram to explicitly state what component is received the camera data.

## Description of use cases

**Authenticate:** User enters his username and password to authenticate himself to the system.


**Access most recent data:** View what information was last captured by the camera. For example, let's say a camera is positioned above a waiting area of an hospital. This use case addresses our user's need to know how many people are currently in the waiting area so that they may know whether or not they want to head over to that hospital or try another one.


**Access time specific data:** View what data was captured by the camera on a specific time. Could be useful for example if a user wants to make sure no one was spotted by the camera at night when no one is supposed to be there.


**Access average statistics:** View aggregations of the past data captured by the camera in order to be able to perceive trends. Statistics will be available on a daily/monthly/yearly basis and graphs will be provided in order to communicate the data more clearly.


**Select camera to enquire about:** Before being able to view the data captured by a camera (either most recent data/time specific data/average statistics), the user needs to select which camera the data is coming from. As discussed with the client, the user will first select which location he wants to learn about, and then will have to select a camera from the list of cameras available at that location.


**Log out:** The user disconnects from the system and closes his session.


**Create user:** Administrative function which lets administrators create customer accounts. Account creation is done manually due to the small scale of the system.


**Send footage data:** Using a to be defined format, footage data will be sent to the central server which will take this data and persist it.

**Receive footage data:** Receives camera footage data from various sources and persists the data. The camera footage data can come from a variety of sources, but will have to follow a format yet to be defined.

## Additional information


The principal actor for our system is the person querying the system to find out what the system has extracted out of the footage captured with the camera attached to the system. 


The main idea behind the system is that we use a camera to monitor a "zone", and then use image recognition techniques to extract data from the footage captured by the camera. 


Right now, we are limiting ourselves to only recording the amount of people that showed up in front of the camera. All of our use cases are centered around the idea that we have cameras connected to our systems that monitor zones of interest to our customers, and with the help of a interface we need to enable our customers to view the data captured by the cameras that we are collecting for them
## Purpose of page
This page keeps track of the main actors interacting with our system and what these interactions are.

## Use case diagram
![Use case diagram](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/useCaseDiagram.png)

## Description of actors

**Customer:** The main user of our system. Refers to anyone who is interested in viewing the image data we have captured. There are two classes of customer planned right now, one that has the permission to see the actual images that the system has processed to extract information from and one which does not.

**Administrator:** Special user with user administration privileges. Can do everything a standard user does on top of his special powers. With that said, it is unknown right now whether this type of user would have access to data from every single camera associated with the system or only certain cameras to which he is granted access.


**Third Party System:** Any system querying information from our system through the planned REST API. If a some system not developed by us wishes to show information captured by one of the cameras integrated with our system on his own user interface, he can do so by querying the REST API to get the data and then show it on his own terms.


## Description of use cases

** Authenticate:** User enters his username and password to authenticate himself to the system.

## Additional information


The principal actor for our system is the person querying the system to find out what the system has extracted out of the footage captured with the camera attached to the system. 


We are also accounting for the need to create users for our system. Right now, we will assume that this will be done by an administrator manually on request.


As we are planning to offer an API allowing automated access, this actor may take many form. He could be for example someone using the web interface we are developing, or someone using an application not developed by us (external system) that displays data it gets using our API.


This actor could also be using our system for very different reasons. What we are developing is a technology that could be used in a variety of ways. 


The one we are focusing on is the one where a camera is positioned above a waiting area and users want to learn in advance how many people are waiting there. In this case the actor is some kind of client. 


Another case we are picturing is the one where a camera is positioned above a parking area and users want to know if there is space in the parking lot. In that case the actor is either a driver wanting to know if there is enough space in the lot for him to park his car, or a parking lot agent wanting to know if the parking lot is full.
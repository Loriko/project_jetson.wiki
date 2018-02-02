## Purpose of page
This page will be used to illustrate the key scenario that our users will use our system for.

## Storyboard of key scenario
This storyboard pretends that we have cameras set up at various DMVs and will be using them to present the functionality of the system at the end of the year. Most likely, this will not happen. We will instead use a room made available by the University of Ottawa to install our cameras. However, the functionality of the system remains the same.


The following images describe how the cameras will be installed in vague details:


![](https://img-9gag-fun.9cache.com/photo/ax121OW_700b.jpg)
![](https://i.imgur.com/Stv68zc.png)


The following images describe the experience of a customer using the application's web interface on his laptop to enquire about the current wait times at the DMV.


![](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/amvStoryboard/amvStoryBoardStep1.png)
![](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/amvStoryboard/amvStoryBoardStep2.png)
![](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/amvStoryboard/amvStoryBoardStep3.png)
![](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/amvStoryboard/amvStoryboardStep4.png)


## Explanation of storyboard
We are very unsure of the actual demonstration that will be made in the end because our demo is based entirely off the information that the professor will provide us. The system is made to recognize humans and count how many of them are present in the footage captured by the camera.


From the first image shown above, we can see customers lining up for a DMV. It is assumed that customers for the DMV are lining up outside. 
Our system is setup on the top right corner of the building for the DMV. The system recognizes that there are currently 7 humans standing outside the DMV. The system recognizes and counts all the humans lined up in real-time. The estimated time for waiting is calculated based off the number of humans lined up currently in the line and determines that wait number by estimating already that every customer will take about 5 minutes. So it takes the 5 minutes and multiplies it by the number of humans standing in line to give an estimate of how long it will take. It can also send that estimated wait time number to the DMV's website from the system.

The second image shows the wait time now that one customer is now being served and there is a 5 minute decrease to the first wait time.


The mockups describe in little details the web interface we are building to allow our customers to view the data the cameras are collecting. This data only consists of the number of people captured by the camera for now. The web interface will need to be drastically improved to be both more pleasant and usable.


What is most important about the mockups is the flow of actions that need to be performed to perform a common task (View recent camera data use case):
1. User signs in
2. User selects location to view camera data of
3. User is presented with the cameras installed at this location and selects which one he wants to view data from
4. User is presented with the most recent data collected by the camera


The last mockup shows a picture. This is not meant to be a recently updated picture captured by the camera but a sample picture taken randomly to show for each camera what area is monitored.
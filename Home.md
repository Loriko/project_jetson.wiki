## Project Summary

Project Type: Real-Time Object Monitoring System

We are planning to build a monitoring system that will take input footage it collects from a camera, process it on a frame by frame basis and present it in a way that it can be read by a non technical user.
The purpose of this system is to track real-time statistics of people in an indoor facility, such as in a bank.
Many features can be offered to users such as a variety of key statistics (busiest hour of the day, busiest day of the week, least busy hour of the day, least busy day of the week, hourly averages, weekly averages, etc.), and a real-time statistics feed. 
 
To do so, we are planning to use Nvidia's Jetson TX2 embedded system that we will attach to one or many cameras and will have to connect the system to a web server which will forward requests to a Web API that will take care of storing the data in a database, calculating statistics, managing users and serving read requests from the front-end browser. 
A web interface (HTML pages through browser) will be created for the front-end and will allow the statistics extracted from the camera footage to be read painlessly.

What we are building is a proof of concept for the implementation of an application for an existing image recognition technology (provided by the client) inside an embedded system. 
The reason for this is that there are privacy concerns that restrict us from sending the images captured from the camera directly to a powerful mainframe 
that would analyze the images. For now, all we want to extract from the pictures are how many people are present in the footage at a given time, and only store key images (locally on the board, available by privileged requests only) based on user criteria (example: save a picture where the number of clients exceeds 20).

## Roles

* Project Manager: Sarmad
* Business Analyst: Francis
* QA Manager: Umar
* Build Manager: Kevin 
* Architect: Mohamed 

* Lead Developer for Embedded system: Francis 
* Lead Developer for Web API: Mohamed
* Lead Developer for Web Server: Kevin
* Lead Developer for Front-End: Umar [Note: Front-End means the HTML pages that are returned by the WebServer, without the data to be inserted by the WebServer]
* Lead Developer for Database: Sarmad
* Lead Developer for Machine Learning/Training (If required): TBD 
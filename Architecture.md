## Purpose of page
This page is meant to specify what components make up the system and how they connect together.

## Introduction
The complete system is a combination of separate systems interacting with each other. The aim of the system is to provide a way to extract information from a footage captured by a camera, and provide an interface so that a non technical user may read this data. In order to accomplish this feature, we have identified the need to build the components listed below. 

## Architecture
The entire system will use a combination of:
1. Observe and React Architecture (Image capture and processing system)
2. Client-Server Architecture (Front-End + Back-end + Database)

## Definition of components
The system is made up of the following components:
* Image capture and processing system: Embedded system to be directly linked with a camera module. An OS (most likely a Linux distribution, preferably a RTOS) must be flashed to the development board. The system would require the OpenCV library to be installed as well as drivers for the camera module. A program written in Python or another language compatible with the OpenCV library will be executed by the system. The system must be connected to a back-end server which will receive the output results of the real-time image processing.
* Back-end (cloud server): A back-end server (based on the ASP.NET Core open-source Framework) that will be dedicated to receive the data from the image processing system. The back-end will be responsible for properly storing information in a separate database.
The back-end will offer a web service (most likely REST) that will act as an API between the back-end and the front-end (UI application) for data retrieval requests.
* Database: A simple database that the back-end (cloud server) will use to persist its data. An open-source Relational Database Management System (RDBMS), such as MySQL should be enough for our simple database. 
* Front-end Application: A web application with the main goal of displaying real-time data to the end-user. A web-service is called frequently to display real-time statistics into a dynamic graph.
Depending on requirements, the user may or may not have the capability to request and view graphs in the past, by specifying a start date (Format: Day:Hour:Minute) and an end date.
The use of a JavaScript Framework (TBD) which is compatible with ASP.Net Core, will be used for the front-end. An API for dynamic graph creation is required, and Google Charts API will be used.

## Deployment diagram
![Deployment Diagram](https://drive.google.com/uc?id=1EK6MOuzVCiagPUFB1H1uob39aaFWglD3)

## Technologies

These are the goals for our technology choices, depending on roadblocks, these may change.

1. Embedded System
1.1. OS: Linux (TBD)
1.2. Language: Python
1.3. Libraries: OpenCV, ...
1.4. Hardware: Nvidia Jetson (Model TBD)

2. Embedded System <-> Back-end: Python HTTP Library for Web Service calls

3. Back-end: 
3.1. ASP.Net Core Framework
3.2. C# Language
3.3. Microsoft library for API Creation
3.4. Server running on Windows 10

4. Back-end <-> Database : MySQL.Data Library for ASP.Net Core

5. Database
5.1. MySQL RDBMS

6. Front-end
6.1. A choice of a JavaScript Framework (up to Front-End Lead Developer)
6.2. Must have an HTTP Library for web service calls
6.3. Google Charts API (for Graphs)
6.4. Google Chrome (Web Browser)
6.5. Windows 10 OS


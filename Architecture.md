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
* Back-end (API): A back-end server (based on the ASP.NET Core open-source Framework) that will be dedicated to receive the data from the image processing system. The back-end will be responsible for properly storing information in a separate database.
The back-end will offer HTTP/HTTPS web services (with JSON responses) that will act as an API between the back-end and the front-end (UI application) for data retrieval requests from the front-end, data storage requests from the embedded system and user authentication requests.
* Database: A simple database that the back-end will use to persist its data. An open-source Relational Database Management System (RDBMS), such as MySQL should be enough for our simple database. 
* Front-end Application: A web application with the main goal of displaying real-time data to the end-user. A web-service is called frequently to obtain, process (JSON format) and display real-time statistics into a dynamic graph.
Depending on requirements, the user may or may not have the capability to request and view graphs in the past, by specifying a start date (Format: Day:Hour:Minute) and an end date.
The use of a JavaScript Framework (TBD) which is compatible with ASP.Net Core, will be used for the front-end. An API for dynamic graph creation is required, and Google Charts API will be used.

## Deployment diagram
![Deployment Diagram](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/deploymentDiagram.png)

## Technologies

These are the goals for our technology choices, depending on roadblocks, these may change.

0. Host PC for Setting Up and Training Embedded System
	* OS: Ubuntu 16.04 (Nvidia Jetson Setup Requirement)
	* TensorFlow for Ubuntu (training model creation) https://www.tensorflow.org/install/install_linux 

1. Embedded System
	
	Prototype:
	* OS: Windows 10
	* Programming Language: Python v2.7.5
	* OpenCV for Python on Windows : http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_setup/py_setup_in_windows/py_setup_in_windows.html
	* TensorFlow Python API r1.5 : https://www.tensorflow.org/api_docs/python/
	
	Intended Device:
	* OS: Linux For Tegra v28.1 (Custom Ubuntu)
	* SDK: Nvidia Jetpack v3.1
	
	* Programming Language: Python v3.6.4 
	* Libraries: 
		* OpenCV Unix v3.4.0 (with all prerequisite packages) 
			* https://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html
			* https://sourceforge.net/projects/opencvlibrary/
		* TensorRT v2.1 (included in Jetpack SDK)
			* https://devblogs.nvidia.com/tensorrt-3-faster-tensorflow-inference/
			* Python API, Allows importing TensorFlow models
	* Hardware: Nvidia Jetson TX2

2. Embedded System <-> Back-end: Standard Python Restful HTTP Requests https://stackoverflow.com/questions/17301938/making-a-request-to-a-restful-api-using-python

3. Back-end: 
	* Framework: ASP.Net Core v2.0 https://docs.microsoft.com/en-us/aspnet/core/
	* Programming Language: C#
	* Libraries: NewtonSoft Json.Net v11.0.1 https://www.newtonsoft.com/json
	* OS: Deployed on cloud server (https://github.com/Loriko/project_jetson/wiki/Cloud-Server)

4. Back-end <-> Database: MySQL.Data v6.10.6 Library https://www.nuget.org/packages/MySql.Data/6.10.6

5. Database: 
	* RDBMS: MySQL v5.7.21 64-Bit https://dev.mysql.com/downloads/mysql/
	* OS: Deployed on cloud server (https://github.com/Loriko/project_jetson/wiki/Cloud-Server)

6. Front-end
	* Plain HTML5, CSS3 and JavaScript (No Framework Needed)
	* Graph API: Google Charts API https://developers.google.com/chart/
	* Browser: Google Chrome v60.0.3112.78 http://www.filepuma.com/download/google_chrome_64bit_60.0.3112.78-16030/
	* OS: Windows 10 64-Bit

7. Front-End <-> Back-end API: JavaScript HTTP GET and POST Requests

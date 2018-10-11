## Purpose of page
This page is meant to specify what components make up the system and how they connect together.

## Introduction
The complete system is a combination of two separate systems interacting with each other. The aim of the system is to provide a way to extract information from a footage captured by a camera, and provide an interface so that a non technical user may read this data. In order to accomplish this feature, we have identified the need to build the components listed below. 

## Architecture
The entire system will use a combination of:
1. Observe and React Architecture (Image capture and processing system)
2. Client-Server Architecture (Front-End + Back-end + Database)

## Definition of components
The system is made up of the following components:
* Image capture and processing system: This system could be any computer with at least one camera module capable of sending HTTP requests with the data obtained from the camera(s). For this specific project, the embedded system will be the Nvidia Jetson TX2 running a custom Linux Ubuntu OS, a program (with algorithms) provided by the client to capture and process footage, as well as our own program (in Python) that will send the data from the processed footage to the Web API.
* Web Server: Will be responsible for receiving HTTP requests from a browser, combining the data to predefined HTML Web Pages and returning those web pages to the browser (front-end client).
* Web API: An API that will be dedicated to receive, perform calculations and persist the data from the image processing system. The Web API will also be able to provide various data to external systems through HTTP requests.
* Database: A simple database that the Web-API and Web Server will use to persist and query its data. An open-source Relational Database Management System (RDBMS), such as MySQL should be enough for our simple database. 
* Front-end: HTML pages using Bootstrap and Jquery, with the main goal of displaying data to the end-user. This will include graphs for past statistics.

## Key Notes
* Note for HTTP/HTTPS (connections in deployment diagram): These must be requests/responses with only JSON within the body.
* The Web Server allows future expansion (scalability, interoperability) of the system to any front-end software capable of performing HTTP/HTTPS Requests (i.e. mobile application, desktop application, etc.).
* The Web API allows future expansion (scalability, interoperability) of the system to any custom (not the Jetson TX2) image capture and processing system that supports HTTP/HTTPS and is capable of running the data transmittal application developed by us or this could even be a custom data transmittal application as well.

## Deployment diagram
![Deployment Diagram](https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/deploymentDiagram.jpg)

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

2. Embedded System <-> Web API: HTTP Requests/Responses https://stackoverflow.com/questions/17301938/making-a-request-to-a-restful-api-using-python

3. Web API: 
	* Framework: ASP.Net Core v2.0 https://docs.microsoft.com/en-us/aspnet/core/
	* Programming Language: C#
	* Libraries (Optional): NewtonSoft Json.Net v11.0.1 https://www.newtonsoft.com/json
	* OS: Will be deployed on cloud server (https://github.com/Loriko/project_jetson/wiki/Cloud-Server)

4. Web API <-> Database: MySQL.Data v6.10.6 Library https://www.nuget.org/packages/MySql.Data/6.10.6

5. Database: 
	* RDBMS: MySQL v5.7.21 64-Bit https://dev.mysql.com/downloads/mysql/
	* OS: Deployed on cloud server (https://github.com/Loriko/project_jetson/wiki/Cloud-Server)

6. Front-end (HTML Pages on Browser):
	* HTML5, CSS3, Bootstrap and JavaScript/Jquery
	* Graph API: Google Charts API https://developers.google.com/chart/
	* Browser: Google Chrome v60.0.3112.78 http://www.filepuma.com/download/google_chrome_64bit_60.0.3112.78-16030/
	* OS: Windows 10 64-Bit

7. Web Server:
	* Same technology as used for the Web API.
	* Additional technology to be added as we progress.
	
8. Web Server <-> Browser: 
	* Requests from browser: JavaScript HTTP GET Requests for HTML pages.
	* Responses to browser: HTTP Responses to browser.

## Critical Scenario #1 as an Interaction Diagram

Details about Critical Scenario #1 can be found [here](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-1-successful-access-to-camera-sighting-statistics-and-graphs).

This interaction diagram shows how the system's architecture supports the implementation of critical scenario #1: Successful access to camera sighting statistics and graphs.

Please note that the scenario has been cut short in the implementation diagram as the diagram stops when the camera details page is shown, where as the scenario goes up to the showing of the camera history page. We didn't bother including this last step in the interaction diagram as there are many implementation details we still need to define in order to execute this last step.

Please also note that most of the alternatives were not shown on the diagram in order to reduce its complexity.

![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/FinalInteractionDiagram-Page-1.png?raw=true)

## Critical Scenario #2 as an Interaction Diagram

Details about Critical Scenario #2 can be found [here](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-2-successful-camera-registration).

This interaction diagram shows how the system's architecture supports the implementation of critical scenario #2: Successful Camera Registration.

Please note that the alternatives were not shown on the diagram in order to reduce its complexity.

![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/FinalInteractionDiagram-Page-2.png?raw=true)

## Significant Components of System and Dependencies Between Them

The following section will assume the existance of three systems:
1. Camera System: System which transmits real-time data to the back-end system.
2. External System(s): External system that requests data (no web pages) from the back-end's Web API and uses it in their own system (mobile app, external web application, etc.).
3. Back-end System: Includes the Web Server, the Web API and the database.

### Most Significant API Call(s):

#### The following code indicates the most important API call of the entire system, used to persist all statistics obtained, performed by the Camera System (Jetson TX2 or other) and received by the Web API:
```cs
/// <summary>
/// API service that allows a capture system to store statistics into the database by providing a DataMessage Object.
/// </summary>
/// <param name="receivedMessage">DataMessage object received from a capture system. May contain PerSecondStat from multiple cameras.</param>
/// <returns>HTTP Response (401, 400, 200 or 500) with or without response object in body.</returns>
[HttpPost] // HTTP POST REQUEST
[Route("DataMessage")] // "api/datareceival/datamessage"
public IActionResult DataMessage([FromBody] DataMessage receivedMessage)

// Objects involved in call contain the following attributes:

// DataMessage attributes:
/*
	API Key provided to the capture system must be provided with every call for authorization purposes:
		string API_Key
	An array of PerSecondStat objects to persist:
		PerSecondStat[] RealTimeStats
*/

// PerSecondStat attributes:
/*
	Date and Time Information in MySQL Format, representing the exact second represented by the statistics in this object.
		string DateTime
	The ID of the camera which produced these statistics for this exact second.
		int CameraId
	Statistic #1: Stores the number of people identified within the second.
		int NumTrackedPeople
	Statistic #2: Indicates if the embedded system has stored an image locally of this second. This happens when a key statistic has occured. 
		bool HasSavedImage
*/
```

### Packages of Back-end Components: Web Server and Web API

#### Source Folder Structure: Part 1
<p align="center">
  <img src="https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/source-folder-part-1.png" width="1080"/>
</p>

#### Source Folder Structure: Part 2
<p align="center">
  <img src="https://raw.githubusercontent.com/Loriko/group2049-project/master/documentation/diagrams/png/source-folder-part-2.png" width="1080"/>
</p>

#### Classes:
Contains various classes used for a variety of reasons througout the backend software.

#### Data Request Classes:
Classes that are sent in the JSON body of HTTP Requests from External Systems to the Web API in order to acquire data. Specifies the exact attributes required when the object is sent as JSON by External Systems and is essential for the JSON deserialization into .NET classes as well.

#### Data Response Classes:
Classes that are sent in the JSON body of HTTP Responses from the Web API to External Systems in response to Data Requests. These .NET objects are serialized into JSON when the HTTP Response is sent.

#### Entity Definition Classes:
Classes that are sent in the JSON body of HTTP Requests from the Camera System to the Web API in order to persist data. Specifies the exact attributes required when the object is sent as JSON by the Capture System and is essential for the JSON deserialization into .NET classes as well.

#### Error Response Classes:
Classes representing error message objects that are sent in the JSON body of HTTP Responses when an invalid HTTP request is received from the Capture System or External Systems. These classes contain a string error message attribute and possibly other attributes.

#### Controllers:
Interfaces offered by the Back-end System that provide users with a variety of actions that can be called in order to request web pages or request/send data to/from the Back-end System.

#### API Controllers:
Contains controllers specific to the Web API. Data Receival controller which supports data persist requests from Camera Systems. Data Request controller which supports data requests from External Systems.

#### Front-End Controllers:
Contains controllers specific to the Web Server. Supports all requests to web pages (Views) accessible through the UI and transfer of data/files sent via web forms to the Web Server. 

#### Models:
Contains classes representing models for the components of the Back-end system.

#### API Models:
Models used strictly by the Web API (i.e. API Key model).

#### DB Models:
Models used by the Web API and Web Server when calling the Database Query Service. These models replicate (columns become attributes) the MySQL entities (tables) as .NET objects. These models also contain read-only string attributes for the MySQL column names and the table names. Any modification to the MySQL entity in the database schema must be performed to the corresponding DB Model.

#### View Models:
Models used strictly by the Web Server. Supports inserting data into web pages (Views) before being displayed to the web client. Used by the services dedicated to the Web Server.

#### Services:
Contains all services used by the Web API and Web Server. Services are dedicated for use by either the Web API or the Web Server, with the exception of the Database Query Service (and Helper Services). The Database Query Service is dedicated for database communication and is called by both the Web API services and Web Server services.

#### Helper Services:
Contains static classes used by the Web API, Web Server or both. The purpose of having these helper classes is to reduce code duplication, improve reusability and reduce complexity of the logic in controllers and other services. 

#### View Components:
Called by Views for the instantiation and displaying of reusable components from the Components package. 

#### Views:
Template web pages which can have dynamic data inserted into them before being displayed. These Views are the UI of the system. 

#### Components:
Reusable UI components that are used by multiple Views.

## Error Handling
The philosophy behind our use of exceptions is that if our software was perfect, that we validated every single piece of data our users presented to us and that we fixed every single bug present in our software, then no exception should ever be thrown. 

Exceptions should mean something and thus should always be logged at error level when caught. That was a developer can look at the logs and figure out where the bugs in the software lie and go on to fix them. Every single exception that occurs in our system indicate that a bug occurred. 

Particularly, we want to avoid cases where we have “accepted/expected exceptions” where some exceptions always happen when the user does a certain thing but we have come to accept them as inconsequential exceptions that do not indicate that any problem has really occurred. If something is not really a problem then no exception should be thrown.

Moreover, right now our main error handling strategy is to log every exception in our logs with the "Error" log level. We detail how this is done by using one of our critical scenarios in our [critical scenario page](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-2-successful-camera-registration-1).

We also have a mechanism in place to log to the "fatal" level every unhandled exception which makes isn't caught by anything and would crash the app. Here is the code that performs this:

```c#
[STAThread]
public static void Main(string[] args)
{
    AppDomain currentDomain = AppDomain.CurrentDomain;
    // Handler for unhandled exceptions.
    currentDomain.UnhandledException += GlobalUnhandledExceptionHandler;
    BuildWebHost(args).Run();
}

private static void GlobalUnhandledExceptionHandler(object sender, UnhandledExceptionEventArgs e)
{
    Exception ex = (Exception)e.ExceptionObject;
    Logger log = LogManager.GetLogger("UnhandledExceptionHandler");
    log.Fatal(ex);
}
```

The way this code works is quite straightforward, we add an event listener for the UnhandledException event and inside this event listener we log the exception with the fatal log level.

## Persistence
Persistence is done by saving sql representation's of our application's objects inside a mysql database. The process through which these objects end up getting saved inside the database is detailed quite well in our [critical scenario page](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-2-successful-camera-registration-1). The use of the DatabaseQueryService to interface with the database is universal all through-out the app.
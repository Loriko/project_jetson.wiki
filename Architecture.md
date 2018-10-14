## Purpose of page
This page is meant to specify what components make up the system and how they connect together.

## Introduction
The complete system is a combination of two separate systems interacting with each other. The aim of the system is to provide a way to extract information from a footage captured by a camera, and provide an interface so that a non technical user may read this data. In order to accomplish this feature, we have identified the need to build the components listed below. 

## Architecture
The entire system will use a combination of:
1. Observe and React Architecture (Image capture and processing system)
2. Client-Server Architecture (Front-End + Back-end + Database)

## Significant Components of System and Dependencies Between Them

The following section will assume the existance of three systems:
1. Camera System: System which transmits real-time data to the back-end system.
2. External System(s): External system that requests data (no web pages) from the back-end's Web API and uses it in their own system (mobile app, external web application, etc.).
3. Back-end System: Includes the Web Server, the Web API and the database.

### Significant Components Diagram (Camera System + Back-end System)
<p align="center">
  <img src="https://raw.githubusercontent.com/Loriko/project_jetson/master/documentation/diagrams/png/MVC%20Pattern%20of%20Back-End%20System.png" width="1080"/>
</p>

### Model-View-Controller (MVC) Pattern of the System Demonstrated By Example
The following diagram represents the interactions among components in the system for the Register New Camera user story.
<p align="center">
  <img src="https://raw.githubusercontent.com/Loriko/project_jetson/master/documentation/diagrams/png/MVC_Pattern_Camera_Example%20.png" width="1080"/>
</p>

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
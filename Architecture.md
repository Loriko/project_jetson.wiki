## Purpose of page
This page is meant to specify what components make up the system and how they connect together.

## Introduction
The complete system is a combination of separate systems interacting with each other. The aim of the system is to provide a way to extract information from a footage captured by a camera, and provide an interface so that a non technical user may read this data. In order to accomplish this feature, we have identified the need to build the components listed below. 

## Definition of components
The system is made up of the following components :
* Image processing system: Embedded system to be directly linked with a camera. Will likely be built in either C or C++. This is the system that will apply image recognition techniques to the camera footage in order to extract information (such as the amount of people shown in the footage)
* Cloud server: Backend system that will be dedicated to storing the data the image processing system extracts from the footage it observes. Will also contain a REST API to enable queries on the data
* Database: Simple database that the cloud server will use to persist its data. A NoSQL database would be preferable for learning purposes but most RDBMS should be usable
* Web interface: Interacts with the REST API of the cloud server to display the data gathered by the image processing system through a web interface

## Deployment diagram
![Deployment Diagram](https://drive.google.com/uc?id=1EK6MOuzVCiagPUFB1H1uob39aaFWglD3)
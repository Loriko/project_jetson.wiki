## Purpose of page
This page is meant to specify what components make up the system and how they connect together.

## Type of system
The complete system is actually a combination of separate systems:
* Image processing system: Embedded system to be directly linked with a camera. Will likely be built in either C or C++
* Cloud server: Backend system that will be dedicated to storing the data the image processing system extracts from the footage it observes. Will also contain a REST API to enable queries on the data
* Database: Simple database that the cloud server will use to persist its data. A NoSQL database would be preferable for learning purposes but most RDBMS should be usable
* Web interface: Interacts with the REST API of the cloud server to display the data gathered by the image processing system through a web interface

## Deployment diagram
*Insert first draft of deployment diagram here*
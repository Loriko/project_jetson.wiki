## Purpose of Page

On this page are listed the up-to-date requirements for the project.


## Functional Requirements

### Main Functionality Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|PURPOSE|The system must let its users view how many people passed in front of cameras integrated with the system.|-|
|CURRENT|The system must let its user view for each camera integrated to the system what was the last recorded people count by the camera.|-|
|HISTORY|The system must let users view an overview of the history of the people count data recorded by a camera.|-|
|HISTORY-GRAPH|The system must offer graphs when presenting the camera history to the users.|-|
|ALERT|The system must let its users configure alerts that when triggered will contact the configured people about the alert.|-|
|ALERT-CFG|The system must let alerts be configured to trigger when the people count recorded by a camera reaches a determined amount.|-|
|QUERY|The system must let users view the people count recorded by a camera on a specific date and time.|-|
|ACT-CREATE|The system must let administrators create user accounts|-|
|PWD-CHANGE|The system must let its users modify their password.|-|
|RGSTR-CAMERA|The system must let its users register a camera to integrate with the system|-|
|CAMERA_LOC|The system must lets its users view for each location what cameras are positioned there|-|
|PERMISION-GIVE|The system must let users who possess a camera authorize other users to view people count data pertaining to that camera.|-|

## Additional Information

As this is a "Proof of Concept" type of project, we have no non functional requirements as the degree of performance of the system isn't a concern to the client.


Furthermore, when we talk about the system in the requirements, we are referring to what is identified as the front-end, back-end and database in our Architecture page. The Image Processing System is for our end a separate system which communicates with our system via a commonly agreed communication protocol and message format. Any system can act as the Image Processing System as long as it communicates with the system properly.
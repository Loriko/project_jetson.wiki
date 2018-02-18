## Purpose of Page

On this page are listed the up-to-date requirements for the project.


## Functional Requirements

### Main Functionality Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|PURPOSE|The system must let users view how many people passed in front of cameras integrated with the system.|-|
|CURRENT|The system must let user view for each camera integrated to the system what was the last recorded people count by the camera.|-|
|COMPARE-AVG|When the system shows the last recorded people count data for a camera, it must also present the average people count for the same day of the week and time.|-|
|HISTORY|The system must let users view an overview of the history of the people count data recorded by a camera.|-|
|HISTORY-GRAPH|The system must offer graphs when presenting the camera history to the users.|-|
|QUERY|The system must let users view the people count recorded by a camera on a specific date and time.|-|

### User Management Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|ACT-CREATE|The system must let administrators create user accounts|-|
|PWD-CHANGE|The system must let users modify their password.|-|
|LOGIN|The system must let users identify themselves to the system.|-|
|LOGOUT|The system must lets users close their session.|-|
|PERMISION-GIVE|The system must let users who possess a camera authorize other users to view people count data pertaining to that camera.|-|
|PRF|The system must let users modify their account preferences.|-|

### Alert Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|ALERT|The system must let users configure alerts that when triggered will contact them to let them know that the conditions that the alert was on the lookout for have occurred.|-|
|ALERT-EMAIL|The system must support contacting people regarding alerts via emails.|-|
|ALERT-CFG|The system must let alerts be configured to trigger when the people count recorded by a camera reaches a determined amount.|-|

### Camera Management Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|CAMERA-DEF|The system must recognize as a camera any device sending to the system people count data with the correct communication protocol and data exchange format.|-|
|RGSTR-CAMERA|The system must let users register a camera to integrate with the system|-|
|CAMERA_LOC|The system must lets users view for each location what cameras are positioned there|-|
|PING|The system must let users see if a camera is offline or online.|-|
|VIEW_IMAGE|The system must let users who possess a camera view the images taken by the camera and sent to the system.|-|
|COLLIDE|The system must let users merge data coming from multiple cameras so that the merged cameras are seen as one.|-|
|COLLIDE_PER|The system must only let the merging of cameras occur when the user requesting the merger possesses every camera to be merged.|-|
|CAMERA-META|The system must lets users see information kept by the system about a camera. This information can include the name of the camera, its placement location, the model of the camera and its resolution.|-|
|CAMERA-OWNER|The system must keep in memory for each camera which user registered it to the system.|-|
|CAMERA-NAME|Every camera integrated with the system must be identified by a name.|-|
|CAMERA-PROTOCOL|The system will must be able to receive and process people count data sent from the cameras with the HTTP protocol.|-|
|CAMERA-FORMAT|The system must be able to process people count data sent from the cameras formatted with the JSON format.

### Security Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|RESTRICT|The system must only let users with view access to a camera view people count data about that camera and know of its existence.|-|
|SECURITY|The system must protect the accounts of its users against non authorized intrusion attempts.|-|
|ENCRYPTION-PWD|The system must encrypt the passwords of its users.|-|
|ENCRYPTION-CAMERA|The system must encrypt the data it receives from cameras integrated with the system.|-|

### API Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|API|The system will offer a REST API to third-party systems.|-|
|API-FORMAT|The system must respond to requests made to its REST API with responses formatted with the JSON format.|-|
|API-DOC|The REST endpoints offered by the system must be documented. The documentation will list the parameters expected from the request and the content of the response of the system.|-|
|API-AUTHEN|The system's REST API must offer a mechanism allowing third party systems wanting to use to API to authenticate themselves to the system through the REST API using a user account's authentication information.|-|
|API-UNAUTHO|The same access restrictions will apply to users accessing the system through the REST API as they do to users accessing the system through the web interface.|-|
|API-CURRENT|The REST API offered by the system must answer queries trying to access the people count last recorded by a camera.|-|
|API-QUERY|The REST API offered by the system must answer queries trying to access the people count recorded on a specific time by a camera.|-|
|API-AVG|The REST API offered by the system must answer queries trying to access the average people count recorded by the system over a specified period.|-|

### Usability Requirements

|Id|Description|Related Test Case Id|
|-|-|-|
|BROWSER|The system must be accessible to users through a web browser.|-|
|BROWSER-SPRT|Every functionality of the system must be accessible through the 2018 version of the Chrome, Safari, Firefox and Edge web browsers.|-|
|US-LOGOUT|From any screen, users must be able to close their sessions with 2 clicks or less.|-|
|US-LOGIN|If a user is not currently authenticated to the system, the authentication form must be present on the home screen.|-|
|US-CURRENT|From the home screen, users must be able to access the last recorded people count data of a camera in 5 clicks or less.|-|
|US-HISTORY|From the home screen, users must be able to access the history of a camera in 5 clicks or less.|-|


## Additional Information

As this is a "Proof of Concept" type of project, we have no non functional requirements as the degree of performance of the system isn't a concern to the client.


Furthermore, when we talk about the system in the requirements, we are referring to what is identified as the front-end, back-end and database in our Architecture page. The Image Processing System is for our end a separate system which communicates with our system via a commonly agreed communication protocol and message format. Any system can act as the Image Processing System as long as it communicates with the system properly.
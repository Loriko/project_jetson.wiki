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
|API-AVG|The REST API offered by the system must answer queries trying to access the average people count recorded by a camera over a specified period.|-|

## Non Functional Requirements

### Primary Non Functional Requirements

#### Usability Requirements

The system's usability is important as the point of building the system is to provide ways for our users to see with a quick glance the data captured by the cameras they connected to our system. As such, one of the focus of the group's work will be to ensure that the system is a breeze to use.

|Id|Description|Related Test Case Id|
|-|-|-|
|BROWSER|The system must be accessible to users through a web browser.|-|
|BROWSER-SPRT|Every functionality of the system must be accessible through the 2018 version of the Chrome, Safari, Firefox and Edge web browsers.|-|
|US-LOGOUT|From any screen, users must be able to close their sessions with 2 clicks or less.|-|
|US-LOGIN|If a user is not currently authenticated to the system, the authentication form must be present on the home screen.|-|
|US-CURRENT|From the home screen, users must be able to access the last recorded people count data of a camera in 5 clicks or less.|-|
|US-HISTORY|From the home screen, users must be able to access the history of a camera in 5 clicks or less.|-|

#### Scalability Requirements

The system consists of a platform to which users send information perceived by their cameras so that this information may be viewed by a multitude of users. It goes without saying that for the system to be a success it needs to be built so that it can support an ever growing number of users and connected cameras.

|Id|Description|Related Test Case Id|
|-|-|-|
|SCAL-CAMERA|The system must be able to simultaneously receive people sighting data from at least 150 camera systems each communicating with the system via their own communication channels.|-|
|SCAL-USERS|The system must be able to serve web pages to at least 30 simultaneous users.|-|
|SCAL-API|The system must be receive and serve at least 50 simultaneous GET requests directed to its REST API.|-|

Note: Each of these requirements are stackable, meaning the system must be able to receive data from 
150 camera systems on top of handling 30 requests for web pages and 50 GET requests.

These numbers were estimated considering that we believe we should be able support the needs of around 30 camera owners. If each camera owner has around 5 cameras to its name, then we need to support 150 camera systems sending the data they capture every few seconds (exact amount of seconds to be determined depending on what is realistically doable). 
Needing to support 50 GET requests comes from 30 of these GET requests being the web server asking the back-end for data to insert into the web pages it is serving. We don't expect massive usage for the REST API so a total of 50 GET requests should be enough to cover the needs of our users.

#### Security Requirements

Because the system has the role of storing data for its users (the people sighting data from the cameras), it is important that the users data is properly protected. Moreover, because the system offers a REST API and needs to constantly be up in order to receive sighting data from the cameras, it is important that it is able to protect itself against a denial of service attack.

|Id|Description|Related Test Case Id|
|-|-|-|
|RESTRICT|The system must only let users with view access to a camera view people count data about that camera and know of its existence.|-|
|SECURITY|The system must protect the accounts of its users against non authorized intrusion attempts.|-|
|ENCRYPTION-PWD|The system must encrypt the passwords of its users.|-|
|DOS-PRTC|The system must be able to protect itself against denial of service attacks.|-|

### Secondary Non Functional Requirements

#### Maintainability Requirements

As the system will be handed to our client upon our graduation in December 2018, it needs to be easily maintainable so that our client can continue using our system with minimum maintenance work.

|Id|Description|Related Test Case Id|
|-|-|-|
|MAINT-DOC|The system must offer brief documentation on all of its features. Well commented code will pass as proper documentation.|-|

#### Expandability Requirements

Upon the handoff of the project to the client, the client might make use of another team of students to build upon the system and add new features. The system needs to take this into account and be expandable.

|Id|Description|Related Test Case Id|
|-|-|-|
|EXP-MOD|The system must be built in a modular fashion.|-|

## Additional Information

When we talk about the system in the requirements, we are referring to what is identified as the front-end, back-end and database in our Architecture page. The Image Processing System is for our end a separate system which communicates with our system via a commonly agreed communication protocol and message format. Any system can act as the Image Processing System as long as it communicates with the system properly.
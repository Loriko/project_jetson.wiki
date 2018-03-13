## Purpose of page

This page is meant to log the team's progress by tracking status reports every milestone.

## Status Report (Due Feb. 9th, 2018)

Sprint 1 from: January 22nd to February 9th

The objectives of this sprint were to:
1. Meet with our client in order to get a narrowed down vision of what the end system will be, and perform requirement elicitation through interview questions. The specific model of the embedded development board (which will be available to use) by Nvidia was also specified, eliminating one of the major unknowns of the project.
2. Enhance and revise the project wiki with the client's vision for the project, key system requirements and narrowed down technology choices.
3. Each member of the team will have to install the technologies for the component they are development lead for, create installation/deployment instructions on the wiki, begin learning, experimenting and researching what capabilities offered by the technology are candidates to use in our implementation of the system and finally, start their "project" (development environment) for the component and upload the files to git-hub.  

Implementation Status: Nothing so far.

Schedule: We are currently a bit behind schedule. Communication in our team needs improvement and members must dedicate more time towards this project.

Planned Sprints: 
We are planning for 2 sprints before the end of the second milestone.

* Sprint 2: February 10th to February 24th [Basic coding of all components, setup and testing of communication between different components, preparing a rough draft for requirements in the form of user stories.]

* Sprint 3: February 25th to March 2nd [Resolving component connection issues, improving and adding to basic code, updating wiki and architecture as we go, work on issues in git hub.]

## Status Report (Due February 24th, 2018)

Sprint 2: February 10th - February 24th

## Status Report (Due Mar 2nd, 2018)

Sprint 3: February 25th - Mar 2nd

Tasks accomplished:
- Basic implementation of the back end
- Basic implementation of the front-end (supporting the last updated camera data use case)
- Basic implementation of the database schema
- Basic implementation of the camera system emulator
- Wrote first draft of our functional requirements
- Validated functional requirements with client

## Status Report (Due Mar 12th, 2018)

Sprint 4: Mar 4th - Mar 10th

Tasks accomplished:
- Web API can now receive HTTP requests from our embedded system stub.
- A web server was added using the same framework as the Web API, is now setup and can render web pages.
- Sample login page and some graphs with hard-coded data can now be viewed.
- Made changes to system architecture to reflect the new web server and the deployment to a Linux cloud server.
- Created the tables for our database
- Web API can connect to a local database instance.
- Made many changes to the wiki, such as the Actors and Use Cases, Non Functional Requirements Test Plan, System Demo, and Algorithms pages.

Tasks for next sprint.
- Connect the web server and Web API and display the data to the front end web pages.
- Fill the database with sample data.
- Set up dynamic charts and graphs based on what info the user wants. e.g. avg, max, min and time frames.
- Add functionality to add new cameras though the front-end/web-server, which will send it to the Web API .
- Create SQL queries for the Web API to retrieve and save stats of cameras in the database.
- Implementing support for other types of averages.
- Continue with more documentation as more features and functionalities are finished.
- Make a system demo with the client to get his feedback on the user interface of the system, and make establish once and for all the correct format of the data we are expecting to get from his algorithm by presenting to him our mock embedded system

We got most of what we planned to get done except connect the front-end/web-server to our Web API. 

Our plan of action is to decide on which issues are the most important to be finished in the next sprint and complete the tasks from last sprint.  We have also changed some roles, specifically, Francis is now the Project Manager and Sarmad is now the business analyst.
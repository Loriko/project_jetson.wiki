## Quality Assurance Strategy
Our quality assurance process must ensure that both our functional and non functional requirements are met.

### Functional Requirements Strategy

The functional requirements of our project can be found on our [Requirements Page](https://github.com/Loriko/project_jetson/wiki/Project-Requirements#functional-requirements).

These requirements are covered with our **User Acceptance Tests** and our **Image Recognition System Integration Tests**.

### Non-Functional Requirements Strategy

The non-functional requirements of our project can be found on our [Requirements Page](https://github.com/Loriko/project_jetson/wiki/Project-Requirements#functional-requirements).

They are divided within 4 groups:
* Usability requirements
* Scalability requirements
* Security requirements
* Maintainability requirements

The Scalability requirements are covered with our **REST API Performance and Scalability Tests**.

The Usability requirements are covered with our **User Acceptance Tests**.

The Security requirements are covered with our **User Acceptance Tests**.

The Maintainability requirements are covered with our **Web Server Unit Tests** and our **REST API Request Validation Tests**.

## Formal Releases

### Release Alpha (ver 0.5-alpha)
The Alpha Version was released on October 13 2018. It marks the point in our system where all the major functionalities are complete and that we have a **fully-integrated system** no longer dependant on stubbing the Image Recognition Systems that feed stats to the system.

The requirements that this release does not meet are documented here: http://google.com.
The main features that it lacks are:
1. The functionality to let a user share "view access" to a camera he registered himself with another user
2. The functionality to let a user sending himself a password reset email which will allow him to reset his password (Nice to have)
3. The functionality to let a user modify his password (Nice to have)
4. The functionality to let the system admin create a new user account
5. The functionality to let the system admin create a new api key
6. The functionality to let the system admin create a new camera key
7. The functionality to identify two cameras as belonging to the same room and viewing a graph containing the two cameras' aggregated stats (Nice to have)
8. The Image Recognition System should send a picture every hour of the last frame that it processed.













### Release Beta (ver 0.8-beta)
The Beta Version will be released on November 16 2018 or before. The beta release should include every feature promised to the client, meaning it will meet the requirements that the alpha release didn't meet documented here http://google.com.

In terms of quality assurance, this release may still contain bugs, but these should have been clearly identified by the now mature testing process and well-tracked in our defect tracking system.

### Official Release (ver 1.0.0)
The Official Release will be released on December 7 2018 or before. The official release aims to be free of all bugs. From the beta version onwards all features should have been implemented, meaning that the time between the beta release and the official release should all be spent perfecting our quality assurance process, identifying every bug and fixing it.

This is the version that will be handed off to the client. Any bug that somehow did not get fixed will have to be clearly documented and communicated to the client.
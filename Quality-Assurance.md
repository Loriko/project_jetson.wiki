## Quality Assurance Strategy
Our quality assurance process must ensure that both our functional and non functional requirements are met.

### Functional Requirements Strategy

The functional requirements of our project can be found on our [Requirements Page](https://github.com/Loriko/project_jetson/wiki/Project-Requirements#functional-requirements).

The **Functional** requirements are covered with our **[User Acceptance Tests](https://github.com/Loriko/project_jetson/wiki/User-Acceptance-Tests)**, our **[Selenium Regression Tests](https://github.com/Loriko/project_jetson/wiki/Selenium-Regression-Tests)**, our **[Image Recognition System Integration Tests](https://github.com/Loriko/project_jetson/wiki/Image-Recognition-System-Integration-Tests)**, our **[Web Server Unit Tests](https://github.com/Loriko/project_jetson/wiki/Web-Server-Unit-Tests)** and our **[REST API Request Validation Tests](https://github.com/Loriko/project_jetson/wiki/REST-API-Request-Validation-Tests)**.

### Non-Functional Requirements Strategy

The non-functional requirements of our project can be found on our [Requirements Page](https://github.com/Loriko/project_jetson/wiki/Project-Requirements#functional-requirements).

They are divided within 4 groups:
* Usability requirements
* Scalability requirements
* Security requirements
* Maintainability requirements

The **Scalability** requirements are covered with our **[REST API Scalability Tests](https://github.com/Loriko/project_jetson/wiki/REST-API-Scalability-Tests)**.

The **Usability** requirements are covered with our **[User Acceptance Tests](https://github.com/Loriko/project_jetson/wiki/User-Acceptance-Tests)** which take verify that the user finds the system pleasant to use.

The **Security** requirements are objective and do not require their own dedicated test suite. They are sufficiently covered with our **[User Acceptance Tests](https://github.com/Loriko/project_jetson/wiki/User-Acceptance-Tests)**.

The **Maintainability** requirements are covered with our **[Web Server Unit Tests](https://github.com/Loriko/project_jetson/wiki/Web-Server-Unit-Tests)** which force us to write maintainable code and give us a quick automated sanity check of the application whenever we make a commit with the help of Travis CI.

## Formal Releases

### Release Alpha (ver 0.5-alpha)
The Alpha Version was released on October 13 2018. It marks the point in our system where all the major functionalities are complete and that we have a **fully-integrated system** no longer dependant on stubbing the Image Recognition Systems that feed stats to the system.

More details about this release including the Quality Assurance report for this release can be found on the [official Release Alpha page](https://github.com/Loriko/project_jetson/releases/tag/v0.5-alpha).

### Release Beta (ver 0.8-beta)
The Beta Version will be released on November 16 2018 or before. The beta release should include every feature promised to the client, meaning it will meet the requirements that the alpha release didn't meet.

In terms of quality assurance, this release may still contain bugs, but these should have been clearly identified by the now mature testing process and well-tracked in our defect tracking system.

### Official Release (ver 1.0)
The Official Release will be released on December 7 2018 or before. The official release aims to be free of all bugs. From the beta version onwards all features should have been implemented, meaning that the time between the beta release and the official release should all be spent perfecting our quality assurance process, identifying every bug and fixing it.

This is the version that will be handed off to the client. Any bug that somehow did not get fixed will have to be clearly documented and communicated to the client.
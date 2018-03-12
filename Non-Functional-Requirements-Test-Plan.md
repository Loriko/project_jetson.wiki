## Purpose of Page
On this we will list for each non functional requirement our general strategy for meeting and ensuring that the non functional has been met.

## Test Plan

### Usability Requirements

#BROWSER-SPRT:

**Design Plan:** When working on the front-end of the application and using third party tools, it will be important to make sure that any tool that gets picked supports the browsers listed in the requirement.
**Testing Plan:** Every time a feature including a change to the front end is pushed, it must be tested with every supported browser before it is approved.

#US-LOGOUT:

**Design Plan:** No matter what modification to the front-end is made, never remove the logout button from the navigation bar in order to ensure that it can be easily accessed.
**Testing Plan:** Every time a feature including a change to the front end is pushed, the reachability of the logout button must be tested for every web page and we must make sure it takes less than 2 clicks to reach..

#US-CURRENT:

**Design Plan:** When working on the front-end of the application, it will be important to make sure that we don't add any steps in the navigation sequence that guides a logged out user to the real-time statistics about a camera of his choice.
**Testing Plan:** Every time a feature including a change to the front end is pushed, we must test how many clicks it takes a logged out user to reach the real time statistics page for a certain camera.

#US-HISTORY:

**Design Plan:** When working on the front-end of the application, it will be important to make sure that we don't add any steps in the navigation sequence that guides a logged out user to the camera history page (page which shows the evolution of the people sighting statistics over time with the help of graphs).
**Testing Plan:** Every time a feature including a change to the front end is pushed, we must test how many clicks it takes a logged out user to reach the camera history page for a certain camera.

### Scalability Requirements

#SCAL-CAMERA:

**Design Plan:** When picking server technologies, give preference to the fast and efficient ones. Also organize the back-end code in a way that the request handling could be shared between multiple servers if need be.
**Testing Plan:** Using a python script, we will create 150 threads in order to emulate 150 cameras that each quasi-simultaneously send a data message containing people sighting information to the back-end and repeat the process for a certain period of time. We will then with the help of the web interface make sure that the data sent by these emulated cameras (threads) is accessible in the web interface, meaning it was correctly received by the back-end.

#SCAL-USERS:

**Design Plan:** We want to ensure that the web server remains very light-weight, such that its job is only to receive requests for web pages and serve these web pages. It will be built (was built) separately from the web api which means that they can each be run on different machines and thus have more resources at their disposal.
**Testing Plan:** Using a python script, we will create 30 threads that each make GET requests to the web server for web pages. We will repeat these requests every 5 seconds for 2 minutes and ensure that each of these requests get served in that 5 seconds interval.

#SCAL-API:

**Design Plan:** One of the problem we anticipate is that in order to meet the requests made to the web api, we will need to extract a lot of information from the database and process many rows of informations. Part of the answer to that problem will be to use a clever indexing strategy on more popular tables of our database (namely PerSecondStat). The second part of our solution will be to aggregate the data in our database and make use of these aggregates to handle requests. For example, we will aggregate the per second statistics into per minute and per hour statistics.
**Testing Plan:** Using a python script, we will create 50 threads that each make GET requests to the web api. We will repeat these requests every 5 seconds for 2 minutes and ensure that each of these requests get served in that 5 seconds interval.

Note: The testing plan of the three scalability requirements must made simultaneously.

### Security Requirements

#RESTRICT:

**Design Plan:** Before accessing any camera resource in the web api, we check that the requester has the permission to view information about that camera. If not, then cut the request short and return a 403 status code. We also review every commit affecting the web api to ensure no backdoor to camera resources which don't check for permissions is created.
**Testing Plan:** We will make requests to every endpoint available in the web api and the web server using a camera id that the authenticated user doesn't have access to. We will do the same but as an unauthenticated user as well. Moreover, we will automate these calls in a python script so that we can test after every change to the web api and web server that nothing has been broken permission wise.
## Critical Scenario Specifications
These two scenarios meet the main functionality requirements and the camera registration requirement addressed on the requirements page. Meeting these requirements is crucial as they provide the benefit of using our system. Scenario 1 and 2 both apply to a customer profile privileged to register cameras to their profile and view camera data (Note: A third party system user is intended to interact with the system just as a customer user would for scenario 1). 

In this section, we will describe the scenarios in general terms. The next section will adapt the scenarios to our test data (DMV environment).

### Scenario 1: Successful access to camera sighting statistics and graphs 

**Requirements Addressed:**
This scenario addresses every requirement in the "Main Requirements" category save for the requirement with id "QUERY", which was judged to be important but not for this iteration of the system.

It also addresses requirements with ids "LOGIN", "CAMERA-LOC" and "CAMERA-NAME".

**Actors:**
The generic "Customer" user is the actor for this scenario.

**Preconditions:**
  1. Administrator (Bob) has registered Customer (John).
  2. Customer (John) has successfully created a profile.

**Normal flow of interactions:**
  1. John enters log-in information and clicks log in.
  2. System verifies John's login information. John entered the correct login informations and passes the authentication test.
  3. Web Interface displays location dropdown field. Note that only locations linked to a camera that John has access to will be shown.
  4. John selects desired location from dropdown field.
  5. Web interface lists cameras in said specific location. 
  6. John indicates which camera to view.
  7. System pulls data related to selected camera.
  8. Web interface displays the last people sighting data received from that camera, along with a “View statistics and Trends over Past Data” option.
  9. John clicks on the “View statistics and Trends over Past Data” option.
  10. Web interface displays graph of plotted data showing the average amount of people that was sighted by the camera each day per month over the last year. Also on the page are options to change the aggregation level of the graph and the monitored time period.

**Alternatives:**
* (Step 1.1) If John entered incorrect authentication information, the system tells him that the username/password combination he entered was invalid and asks him to try again.
* (Step 3.1) If John has access to no camera, then the location selection page displays an apology message and tells him that he doesn't have access to any camera.
* (Step 8.a.1) If no data was received by the system for the camera that John specified, then the system displays an apology message and tells him that the camera he selected has not yet sent over any data
* (Step 8.b.1) If John wishes to see if the amount of people seen by the camera has updated, John clicks refresh to update the last updated count
* (Step 8.b.2) System pulls updated data related to selected camera
* (Step 8.b.3) System refreshes the last updated date shown on the page and if new more recent sighting data was found for the specified camera in the database then it refreshes the "Number of people sighted" count.
* (Step 10.1) If user wishes to see different informations on the graph, then he uses the "Measured values" selector to change the kind of data that is displayed (such as showing total amount of people sighted per month). He can also change the period which is illustrated by the graph by playing with the "Period of time" fields.
* (Step 10.2) The system fetches and computes the data to be used in the new graph.
* (Step 10.3) The system updates the graph using the new information.


### Scenario 2: Successful Camera Registration

**Requirements Addressed:**
This scenario addresses the "CAMERA-DEF", "RGSTR-CAMERA", "CAMERA-META", "CAMERA-OWNER", "CAMERA-NAME" either explicitly or implicitly.

**Actors:**
The generic "Customer" user is the actor for this scenario.

**Preconditions:**
  1. Administrator (Bob) has registered Customer (John)
  2. Customer (John) has successfully created a profile
  3. Customer (John) is logged in

**Normal flow of interactions:**
  1. John chooses to register a camera by clicking on the "Register a camera" link in the top navigation bar.
  2. Web interface displays form for camera credentials.
  3. John completes form and clicks “Register Camera” option.
  4. System verifies completed form and pushes data to database.
  5. Web interface indicates successful camera registration.

**Alternatives:**

  * (Step 3.a.1) If no location is available in the location dropdown, or if none of the locations in the dropdown correspond to the location of the new camera, then John clicks on the “New Location” option.
  * (Step 3.a.2) Pop up form for camera location displays.
  * (Step 3.a.3) John enters the information about the new location and clicks "Create Location". (We assume that correct information is entered, else an error message telling him to enter correct information is displayed. The only kind of incorrect information here would be duplicate values for the name field or a missing name or address).
  * (Step 3.a.4) The location is created, the location modal creation is closed automatically and the newly created location is available for selection in the location selection dropdown. Normal sequence of steps resumes.
  * (Step 3.b.1) If an incorrect value was detected for one of the fields (such as one of the required fields being missing, or incorrect characters used for some of the fields), then the erroneous fields are highlighted and an error message is shown to the user telling him the problem with the values he entered. Execution of interactions resumes to step 3.


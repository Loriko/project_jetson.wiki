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

## High Level Interaction Diagram
For interaction diagrams showing how the system's architecture is used to implement the critical scenarios, check the [architecture page](https://github.com/Loriko/project_jetson/wiki/Architecture#critical-scenario-1-as-an-interaction-diagram).

## Critical Scenarios Illustrated with Code Samples

### Scenario 2: Successful Camera Registration 

#### Preconditions
The user is signed in and has navigated to the camera registration page where he fills in all the fields in the camera registration form

#### Code Explanation

```c#
[HttpPost]
public async Task<IActionResult> RegisterCamera(CameraDetails cameraDetails)
{
    int? currentUserId = HttpContext.Session.GetInt32("currentUserId");

    if (currentUserId == null)
    {
        return RedirectToAction("SignIn", "Home");
    }
    
    cameraDetails.UserId = currentUserId.Value;
    if (!CameraService.RegisterCamera(cameraDetails))
    {
        return View("Error");
    }
    
    CameraInformationList availableCameras = CameraService.GetAllCamerasOwnedByUser(currentUserId.Value);
    return View("ManageCameras", availableCameras);
}
```

0. This controller method is called when a POST request is made to the path "Camera/RegisterCamera" with the post request's body containing the all the fields inside the "CameraDetails" view model under JSON format. This is done when the user clicks submit on the camera registration page after having filled in all the fields.
1. We check if the user is signed in, if not then he is redirected to the "Sign In" page
2. We call what we call a "service" in order to take care of the validation of the form information and if the validation is successful then persisting the information (we will dig deeper into this method). The required services are injected into the controller at the startup of the app.
3. If the "CameraService.RegisterCamera(cameraDetails)" returned false, then it means something went wrong with the camera registration. Therefore we forward our user to the error page to let him now something went wrong. Right now the error page used is our generic error page, this might change in the future depending on the client's priorities. 
4. We call another method of the same service in order to query the database for all the existing cameras available to the user. This service method takes care of querying the database (which returns its results inside a "DBModel") and extracting the information it needs from that "DBModel" and putting inside a view model.
5. We navigate our user to the camera management page. We call the "View" method with our view model "availableCameras" as a parameter. This call looks up a view (.cshtml file containing html markup structuring our web page) with the name "ManageCameras.cshtml" (if no parameter is specified when calling "View", a view with the same name as the controller method is looked up) and fills in the "slots" requiring dynamic data from our view model with data from the view model.

Let's now dig deeper in the CameraService.getCameraStatisticsForNowById(cameraId) method call.

```c#
public bool RegisterCamera(CameraDetails cameraDetails)
{
    try
    {
        if (cameraDetails.UploadedImage == null || PerformCameraImageUpload(cameraDetails))
        {
            return _dbQueryService.PersistExistingCameraByCameraKey(new DatabaseCamera(cameraDetails));
        }
    }
    catch (Exception e)
    {
        logger.Error(e, "Unhandled exception occured while trying to register camera");
    }

    return false;
}
```

0. This method takes as a parameter a view model representing the camera which is to be registered.
1. First, if an image is to be uploaded we try to save to the server's file system the image that can be associated with a camera during camera registration. This method will do some validation on the image like checking if it's under 5 MB. This method won't be covered in details but basically returns true or false depending on whether the upload succeeds or not.
2. If the camera upload check succeeds, we proceed to persist the view model by storing it inside our "mysql" database. This is done by calling a method from the "_dbQueryService", which is the service **exclusively** in charge of interacting with the database. From that service we call the "PersistExistingCameraByCameraKey" method which takes care of persisting the camera. This method takes a "DatabaseCamera", which is a "DBModel", so we have to convert our "CameraDetails" view model to a DBModel. This is easily done with a constructor inside the CameraDetails view model which makes the mapping between the properties of the view model and its own properties.
3. If an exception is thrown while the image is being saved or the camera is being persisted, the exception is caught and logged. The method then returns false so that the controller method can know that something went wrong and return the error page.

Let's now dig deeper in the _dbQueryService.PersistExistingCameraByCameraKey(new DatabaseCamera(cameraDetails)) method call.

```c#
public bool PersistExistingCameraByCameraKey(DatabaseCamera databaseCamera)
{
    using (MySqlConnection conn = GetConnection())
    {
        if (databaseCamera.ImagePath != null)
        {
            databaseCamera.ImagePath = databaseCamera.ImagePath.Replace("\\", "/");
        }

        //We use formatNullableString for non nullable strings so that
        //we don't accidently insert an empty string and instead cause an SQL exception
        string query = $"UPDATE {DatabaseCamera.TABLE_NAME} SET " +
                       $"{DatabaseCamera.CAMERA_NAME_LABEL} = {formatNullableString(databaseCamera.CameraName)}," +
                       $"{DatabaseCamera.RESOLUTION_LABEL} = {formatNullableString(databaseCamera.Resolution)}," +
                       $"{DatabaseCamera.BRAND_LABEL} = {formatNullableString(databaseCamera.Brand)}," +
                       $"{DatabaseCamera.MODEL_LABEL} = {formatNullableString(databaseCamera.Model)}," +
                       $"{DatabaseCamera.MONITORED_AREA_LABEL} = {formatNullableString(databaseCamera.MonitoredArea)}," +
                       $"{DatabaseCamera.LOCATION_ID_LABEL} = {formatNullableInt(databaseCamera.LocationId)}," +
                       $"{DatabaseCamera.USER_ID_LABEL} = {formatNullableInt(databaseCamera.UserId)}," +
                       // Ensure that the file path to the image contains only forward slashes, so replace all backslashes with a forward slash.
                       $"{DatabaseCamera.IMAGE_PATH_LABEL} = {formatNullableString(databaseCamera.ImagePath)} " +
                       $"WHERE {DatabaseCamera.CAMERA_KEY_LABEL} = '{databaseCamera.CameraKey}';";
        
        conn.Open();
        MySqlCommand cmd = new MySqlCommand(query, conn);

        int success = cmd.ExecuteNonQuery();
        if (success != 0)
        {
            return true;
        }
    }
    return false;
}
```

0. This method takes a DatabaseCamera, which is a database model representing 1 to 1 the attributes of our camera table in the database.
1. We get a new MySql database connection.
2. We create the query to persist the camera. This is done by using the c# syntax for strings which lets us fill in certain parts of a string by preceding the string with the "$" sign and identifying where we want to insert dynamic data with curly braces and putting the data we want to insert within these curly braces. Here we hardcode the static parts of the query (syntax mostly) and we insert the data specific to our camera model inside our query using this string syntax. Also interesting to note is that we don't hardcode the name of the table and its attributes inside the query and instead we have static constants inside the database model which has a constantly updated values for the table and attribute names.
2. We open the database connection we just got and use it to execute our query.
3. We use the return value from the query execution call to inform us of whether or not the query succeeded and return that value.

An important thing to note here is that we do not create a new camera. There are basically "unclaimed" cameras in the database which have no actual information linked to them save for a "Camera Key". A user who wants to register a camera will first have to get a "Camera Key" from the admin and he will then be able to register a camera if the camera didn't exist, where as he will actually be modifying an almost empty row from the camera database table and filling in the empty information, and linking his own "UserId" to the camera thus claiming the camera.

## Application of Critical Scenarios to the Test Data

### Test Data Environment
The tests conducted for our system are imagined from the point of view of managers and customers of the Department of Motor Vehicles Ontario chain of operation centers (meaning multiple DMV locations) using our system as an interface with the cameras installed in the DMV. In the present section (mostly by referring to our system demo section), we will show how our critical scenarios would run using this test data.

The following map should help picture the area where we are pretending to have our cameras installed:

![](https://i.imgur.com/UHMXQuV.png)

### Test Data Actors
For our critical scenarios, we differentiate the generic customer actor in three different sub-actors that are differentiated not by their privileges but by their goals:

**Managers:** 

Managers are responsible for making sure that there is enough staff to serve every customer that presents itself to one of the DMV centers they are managing in an acceptable amount of time. For this end, they monitors the amount of people detected in real-time by the cameras installed in the DMV centers in order to dynamically allocate staff to the counters in the DMV centers.

Moreover, he uses the graphs provided by the system illustrating the overall people sighting statistics in order to detect trends in the sighting data such as peak times and make forecasts on when he should allocate more staff to the counters in the future.

**Clients:**

Clients are users who are not invested in the system heavily and just want to quickly assess how long they  will have to wait if they go to the DMV at a certain time. They make similar uses of the system as the managers however, as they will look at the real-time data for the waiting area cameras of different DMVs to decide which one they should go to, and will look at the camera history graphs provided by the system in order to be able to tell when is a good time and day of the week to head over to the DMV.

**IT Personnel:**

Setting up a smart camera that periodically sends over data to the system's back-end requires good knowledge in technologies. The DMV centers will most likely have to resort to using a small team of specialists to install a new camera and connect it to our system. These are the users that will make use of camera registering function of our system and use the connection information returned by our system to send over the data from their camera to our system.

### Scenario 1 with Test Data: Successful access to camera sighting statistics and graphs

**Actors:**
DMV managers and DMV clients are both plausible actors for this test scenario.

**Preconditions:**
  1. An administrator has registered Customer (John Doe)
  2. Customer (John Doe) has successfully created a profile
  3. Customer (John Doe) is logged in
  4. Four locations have been created each associated with active cameras (DMV Merivale, DMV Walkley, DMV Ridgemont, DMV Westgate)
  5. The DMV Walkley location has been set up with cameras in the east waiting room, the west waiting room, the entrance, the written test area.

In order to see how the first scenario would be illustrated with the use of test data, please visit the [system demo page](https://github.com/Loriko/project_jetson/wiki/System-Demo#view-camera-history-graphs-use-case) which contains mockups which were built around the use of the DMV test data (Scenario 1 corresponds to the View Camera History Graphs use case, so please use the corresponding Explanation of Mockups section to understand how the mockups flow better).

### Scenario 2 with Test Data: Successful Camera Registration

**Actors:**
IT Personnel is the most likely actor for this test scenario.

**Preconditions:**
  1. An administrator has registered Customer (John Doe)
  2. Customer (John Doe) has successfully created a profile
  3. Customer (John Doe) is logged in


In order to see how the second scenario would be illustrated with the use of test data, please visit the [system demo page](https://github.com/Loriko/project_jetson/wiki/System-Demo#register-camera-use-case) which contains mockups which were built around the use of the DMV test data. Scenario 2 corresponds to the Register Camera use case, so please use the corresponding Explanation of Mockups section to understand how the mockups flow better.

**Additional Information:**
Not illustrated in the mockups is what the IT Personnel would do with the connection information returned by the system. This will be detailed more the next time this page is updated, but put simply, every time he wishes to send information to the system under this camera's name, he will provide the presented camera id and passphrase in the POST request made to the Web API so that the Web API knows that what camera the information it receives is related to using the camera id and whether or not this information really comes from this camera by using the provided passphrase.

## Critical Scenario #1 as an Interaction Diagram

Details about Critical Scenario #1 can be found [here](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-1-successful-access-to-camera-sighting-statistics-and-graphs).

This interaction diagram shows how the system's architecture supports the implementation of critical scenario #1: Successful access to camera sighting statistics and graphs.

Please note that the scenario has been cut short in the implementation diagram as the diagram stops when the camera details page is shown, where as the scenario goes up to the showing of the camera history page. We didn't bother including this last step in the interaction diagram as there are many implementation details we still need to define in order to execute this last step.

Please also note that most of the alternatives were not shown on the diagram in order to reduce its complexity.

![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/FinalInteractionDiagram-Page-1.png?raw=true)

## Critical Scenario #2 as an Interaction Diagram

Details about Critical Scenario #2 can be found [here](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-2-successful-camera-registration).

This interaction diagram shows how the system's architecture supports the implementation of critical scenario #2: Successful Camera Registration.

Please note that the alternatives were not shown on the diagram in order to reduce its complexity.

![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/FinalInteractionDiagram-Page-2.png?raw=true)

## Error Handling
The philosophy behind our use of exceptions is that if our software was perfect, that we validated every single piece of data our users presented to us and that we fixed every single bug present in our software, then no exception should ever be thrown. 

Exceptions should mean something and thus should always be logged at error level when caught. That was a developer can look at the logs and figure out where the bugs in the software lie and go on to fix them. Every single exception that occurs in our system indicate that a bug occurred. 

Particularly, we want to avoid cases where we have “accepted/expected exceptions” where some exceptions always happen when the user does a certain thing but we have come to accept them as inconsequential exceptions that do not indicate that any problem has really occurred. If something is not really a problem then no exception should be thrown.

Moreover, right now our main error handling strategy is to log every exception in our logs with the "Error" log level. We detail how this is done by using one of our critical scenarios in our [critical scenario page](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-2-successful-camera-registration-1).

We also have a mechanism in place to log to the "fatal" level every unhandled exception which makes isn't caught by anything and would crash the app. Here is the code that performs this:

```c#
[STAThread]
public static void Main(string[] args)
{
    AppDomain currentDomain = AppDomain.CurrentDomain;
    // Handler for unhandled exceptions.
    currentDomain.UnhandledException += GlobalUnhandledExceptionHandler;
    BuildWebHost(args).Run();
}

private static void GlobalUnhandledExceptionHandler(object sender, UnhandledExceptionEventArgs e)
{
    Exception ex = (Exception)e.ExceptionObject;
    Logger log = LogManager.GetLogger("UnhandledExceptionHandler");
    log.Fatal(ex);
}
```

The way this code works is quite straightforward, we add an event listener for the UnhandledException event and inside this event listener we log the exception with the fatal log level.

## Persistence
Persistence is done by saving sql representation's of our application's objects inside a mysql database. The process through which these objects end up getting saved inside the database is detailed quite well in our [critical scenario page](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios#scenario-2-successful-camera-registration-1). The use of the DatabaseQueryService to interface with the database is universal all through-out the app.
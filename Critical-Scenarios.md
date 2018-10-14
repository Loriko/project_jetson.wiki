## Critical Scenarios Specification
These two scenarios meet the main functionality requirements and the camera registration requirement addressed on the requirements page. Meeting these requirements is crucial as they provide the benefit of using our system.

In depth details over the specification of the critical scenarios can be found on the [Critical Scenarios Specification page](https://github.com/Loriko/project_jetson/wiki/Critical-Scenarios-Specification).

## High Level Interaction Diagrams

Both interaction diagrams assume that the user is already signed in

## Critical Scenario #1 as an Interaction Diagram

This interaction diagram shows how the system's architecture supports the implementation of critical scenario #1: Successful access to camera sighting statistics and graphs.

This interaction diagram serves as an example of how the **MVC** architecture supports our critical scenario #1. Please note it has been simplified in order to get the message across better (alternatives not shown).

![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/FinalInteractionDiagramReal-Page-1.png?raw=true)

### Critical Scenario #2 as an Interaction Diagram

This interaction diagram shows how the system's architecture supports the implementation of critical scenario #2: Successful Camera Registration.

This interaction diagram serves as an example of how the **MVC** architecture supports our critical scenario #2. Please note it has been simplified in order to get the message across better (alternatives not shown).

![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/FinalInteractionDiagramReal-Page-2.png?raw=true)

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

## Error Handling
The philosophy behind our use of exceptions is that if our software was perfect, that we validated every single piece of data our users presented to us and that we fixed every single bug present in our software, then no exception should ever be thrown. 

Exceptions should mean something and thus should always be logged at error level when caught. That was a developer can look at the logs and figure out where the bugs in the software lie and go on to fix them. Every single exception that occurs in our system indicate that a bug occurred. 

Particularly, we want to avoid cases where we have “accepted/expected exceptions” where some exceptions always happen when the user does a certain thing but we have come to accept them as inconsequential exceptions that do not indicate that any problem has really occurred. If something is not really a problem then no exception should be thrown.

Moreover, right now our main error handling strategy is to log every exception in our logs with the "Error" log level. We detail how this is done in our critical scenario code samples above.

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
Persistence is done by saving sql representation's of our application's objects inside a mysql database. The process through which these objects end up getting saved inside the database is detailed quite well in the code samples above. The use of the DatabaseQueryService to interface with the database is universal all through-out the app.
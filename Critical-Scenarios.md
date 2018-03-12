## Critical Scenario Specifications
These two scenarios meet the main functionality requirements and the camera registration requirement addressed on the requirements page. Meeting these requirements is crucial as they provide the benefit of using our system. Scenario 1 and 2 both apply to a customer profile privileged to register cameras to their profile and view camera data (Note: A third party system user is intended to interact with the system just as a customer user would for scenario 1). 

**Preconditions:**
  1. Administrator (Bob) has registered Customer (John)
  2. Customer (John) has successfully created a profile
  3. Customer is registering IP Camera

**Scenario 1: Successful access to camera sighting statistics and graphs**
  1. John enters log-in information and clicks log in
  2. System verifies login
  3. Web Interface displays location input/ dropdown field
  4. John types out location and selects desired location from field
  5. Web interface lists cameras in said specific location 
  6. John indicates which camera to view
  7. System pulls data related to selected camera
  8. Web interface displays list of calculated data and live count
  9. Web interface displays live camera view
  10. John clicks refresh to update live count
  11. System pulls updated data related to selected camera
  12. Web interface displays “View statistics and Trends over Past Data” option
  13. John clicks on the “View statistics and Trends over Past Data” option
  14. Web interface displays graph of plotted data with option to choose date/time values (avg count at specific time; 
  count at specific time)

**Scenario 2: Successful Camera Registration**
  1. John enters log-in information and clicks log in
  2. System verifies login
  3. John chooses to add camera to his profile
  4. Web interface displays form for camera credentials 
  5. (Optional) John clicks “New Location” option
  6. (Optional) Pop up form for camera location displays
  5. (Optional) John enters the information about the new location and clicks "Create Location"
  7. John completes form and clicks “Register Camera” option
  8. System verifies completed form and pushes data to database
  9. Web interface indicates successful camera registration 


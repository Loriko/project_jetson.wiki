## Persist:
* Description: Called by capture system to persist PerSecondStats from a DataMessage to the database.
* HTTP Request Type: | `POST` |
* Local URL: http://localhost:55556/api/datareceival/persist
* Deployed Server URL: TBD
* Input Object Parameter: DataMessage
* Example Input JSON Body: {"RealTimeStats":[{"UnixTime":1521080558,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true},{"UnixTime":152108058,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true}]}
* Possible Responses:
200 with Success Message (String) in HTTP Response Body <br />
400 with InvalidDataMessageResponseBody Json-Serialized Object in HTTP Response Body <br />
500 with FailedPersistResponseBody Json-Serialized Object in HTTP Response Body <br />

## BELOW IS OUT OF DATE

## GetPerSecondStatsFromTimeInterval:
* Description: Called by Web Server to request all PerSecondStats within an interval of time and return them in a DataMessage.
* HTTP Request Type: | `POST` |
* URL: api/datarequest
* Input Object Parameter: TimeInterval
* Example Input JSON Body: {"StartUnixTime":1521080550,"EndUnixTime":1521080559}
* Possible Responses: 
400 with InvalidTimeIntervalResponseBody Json-Serialized Object <br />
204 <br />
200 with DataMessage object (Json serialized), example: <br />
{"RealTimeStats":[{"UnixTime":1521080558,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true},{"UnixTime":152108058,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true}]}

## GetHourlyAveragesForDayFromRequest:
* Description: Called by Web Server to request the hourly averages of a day (returns an array of 24 Hourly Averages).
* HTTP Request Type: | `POST` |
* URL: api/datarequest
* Input Object Parameter: AveragesOfDayRequest
* Example Input JSON Body: {"SingleSecondTime":{"UnixTime":1521080557}}
* Possible Responses: 
400 with InvalidAveragesOfDayRequestResponseBody Json-Serialized Object <br />
204 <br />
200 with AveragesOfDayResponse object (Json serialized)
	
## GetPerSecondStatFromSingleSecondTime:
* Description: Called by Web Server to request the a single statistic at a given second.
* HTTP Request Type: | `POST` |
* URL: api/datarequest
* Input Object Parameter: SingleSecondTime
* Example Input JSON Body: {"UnixTime":1521080559}
* Possible Responses: 
400 with InvalidSingleSecondTimeResponseBody Json-Serialized Object <br />
204 <br />
200 with PerSecondStats object (Json serialized), example: <br />
{"UnixTime":152108058,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true}	

## GetCamerasFromLocationId:
* Description: Called by Web Server to request all camera objects at a specified location (ID is given in URL).
* HTTP Request Type: | `GET` |
* URL: api/datarequest/location/{LocationId}
* Input Object Parameter: LocationId (Integer, From URL)
* Possible Responses: 
400 with InvalidLocationIdResponseBody Json-Serialized Object <br />
204 <br />
200 with a Json-Serialized Array of camera objects.	
	
	
	
	
	
	
	
	
	
	
	
	
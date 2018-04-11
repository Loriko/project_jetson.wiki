## Persist:
* Description: Called by capture system to persist PerSecondStat objects from a DataMessage object to the database.
* HTTP Request Type: | `POST` |
* Local URL: http://localhost:55556/api/datareceival/persist
* Deployed Server URL: TBD
* Input Object Parameter: DataMessage (Contains an array of multiple PerSecondStat objects)
* Example Input JSON Body:
Here is an example DataMessage transmitted every four seconds from an embedded system containing three cameras.
```json
{
    "RealTimeStats": [{
        "DateTime": "2000-08-30 10:23:45",
        "CameraId": 0,
        "NumTrackedPeople": 5,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:45",
        "CameraId": 1,
        "NumTrackedPeople": 3,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:45",
        "CameraId": 2,
        "NumTrackedPeople": 4,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:46",
        "CameraId": 0,
        "NumTrackedPeople": 4,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:46",
        "CameraId": 1,
        "NumTrackedPeople": 4,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:46",
        "CameraId": 2,
        "NumTrackedPeople": 4,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:47",
        "CameraId": 0,
        "NumTrackedPeople": 15,
        "HasSavedImage": true
    }, {
        "DateTime": "2000-08-30 10:23:47",
        "CameraId": 1,
        "NumTrackedPeople": 2,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:47",
        "CameraId": 2,
        "NumTrackedPeople": 5,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:48",
        "CameraId": 0,
        "NumTrackedPeople": 15,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:48",
        "CameraId": 1,
        "NumTrackedPeople": 2,
        "HasSavedImage": false
    }, {
        "DateTime": "2000-08-30 10:23:48",
        "CameraId": 2,
        "NumTrackedPeople": 8,
        "HasSavedImage": true
    }]
}
``` 
* Possible Responses:
1. **200** with Success Message (String) in HTTP Response Body
2. **400** with InvalidDataMessageResponseBody Json-Serialized Object in HTTP Response Body
3. **500** with FailedPersistResponseBody Json-Serialized Object in HTTP Response Body
* Important Notes:
1. The PerSecondStat object's "DateTime" attribute follows the MySQL DATETIME attribute format [ https://dev.mysql.com/doc/refman/5.7/en/datetime.html ] and is in 24 hour clock format.
2. The PerSecondStat object's "CameraId" attribute must be greater or equal to zero.
3. The PerSecondStat object's "NumTrackedPeople" attribute must be greater or equal to zero.
4. Duplicate PerSecondStat objects for the same CameraId will be eliminated without warning before being persisted to the database.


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
	
	
	
	
	
	
	
	
	
	
	
	
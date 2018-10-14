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
    "PerSecondStats": [{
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
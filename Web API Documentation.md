## Web API Documentation

This is just a quick draft, nothing formal !!!

* **Persist: **
  
	HTTP Request Type: | `POST` |
	
	URL: api/datareceival

	Input Object Parameter: DataMessage
	
	Example Input JSON Body: {"RealTimeStats":[{"UnixTime":1521080558,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true},{"UnixTime":152108058,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true}]}
	
	Possible Responses: 
	
	400 with InvalidDataMessageResponseBody Json-Serialized Object
	
	500 with FailedPersistResponseBody object (Json serialized)


* **GetPerSecondStatsFromTimeInterval: **
  
	HTTP Request Type: | `POST` |
	
	URL: api/datarequest

	Input Object Parameter: TimeInterval
	
	Example Input JSON Body: {"StartUnixTime":1521080550,"EndUnixTime":1521080559}
	
	Possible Responses: 
	
	400 with InvalidTimeIntervalResponseBody Json-Serialized Object
	
	204 
	
	200 with DataMessage object (Json serialized), example: 
	
	{"RealTimeStats":[{"UnixTime":1521080558,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true},{"UnixTime":152108058,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true}]}

* **GetHourlyAveragesForDayFromRequest: **
  
	HTTP Request Type: | `POST` |
	
	URL: api/datarequest

	Input Object Parameter: AveragesOfDayRequest
	
	Example Input JSON Body: {"SingleSecondTime":{"UnixTime":1521080557}}
	
	Possible Responses: 
	
	400 with InvalidAveragesOfDayRequestResponseBody Json-Serialized Object
	
	204 
	
	200 with AveragesOfDayResponse object (Json serialized)
	
* **GetPerSecondStatFromSingleSecondTime: **
  
	HTTP Request Type: | `POST` |
	
	URL: api/datarequest

	Input Object Parameter: SingleSecondTime
	
	Example Input JSON Body: {"UnixTime":1521080559}
	
	Possible Responses: 
	
	400 with InvalidSingleSecondTimeResponseBody Json-Serialized Object
	
	204 
	
	200 with PerSecondStats object (Json serialized), example: 
	{"UnixTime":152108058,"CameraId":5,"NumTrackedPeople":18,"HasSavedImage":true}	
	
* **GetHourlyAveragesForDayFromRequest: **
  
	HTTP Request Type: | `GET` |
	
	URL: api/datarequest/location/{LocationId}

	Input Object Parameter: LocationId (Integer, From URL)
	
	Possible Responses: 
	
	TBD
	
	
	
	
	
	
	
	
	
	
	
	
	
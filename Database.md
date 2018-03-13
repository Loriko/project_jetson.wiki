# EER Diagram
![](https://github.com/Loriko/project_jetson/blob/master/documentation/diagrams/png/dbEER.JPG)

The data is persistent, constantly uploading data to the perSecondStats table and updating the perHourTable.

## Example Illustrations of How Data is Added to Tables

### Address Table
|idAddress|location|
| ---- | ---- |
|1 | DMV Rockland  |

### Camera Table
|idCamera|User_idUser|Address_idAddress|cameraName |
| ---- | ---- | ---- | ---- | 
|1 |  john123 |   1 |TestRoomCam|

### User Table
|idUser|username|password|
| ---- | ---- | ---- |
|1 | john123  |  encrypted |

### perSecondStat Table
|idStat|camera_idCamera|camera_User_idUser | date | time | num Object |
| ---- | ---- | ---- | ---- | ---- | ---- |
|1 | 1  |  1 | 2018-03-12| 20:50:26 | 4|

### persecondstat_has_perhourstat Table
|persecondstat_idStat|persecondstat_camera_idCamera|persecondstat_camera_User_idUser | persecondstat_idHourStat |
| ---- | ---- | ---- | ---- |
|1 | 1  |  1 | 1|

### perhourstat Table
|idHourStat|
| ---- |
|1 |

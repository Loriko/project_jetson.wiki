## Purpose of page
On this page will be listed all the steps new developers will need to go through to setup up their own development environment.

## Summary
There are multiple components making up the system. Each of these components will likely be developed separately with the use of stubs and integrated together once the development of each piece has reached a workable state.

## Detailed Instructions

### Web API as a Back-end:

0. Have a PC running Windows 10 64-Bit.

1. Install Visual Studio 2017 Community (IDE to be used for this component)
* https://www.visualstudio.com/

2. Install ASP.Net Core 2.0 (Runtime v2.0.5) Framework (If was not automatically installed with VS 2017)
* https://www.microsoft.com/net/download/windows 

3. Install MySQL.Data Library and Connect Web API to MySQL Database
* Note: This probably does not need to be redone by other team members, but is there for documentation.
* Open the Visual Studio Solution File: WebAPI.sln
* In the Solution Explorer, Right-Click on the Project (not the solution) and click Manage NuGet Packages...
* In the Browse tab, search for MySQL.Data, Click the MySQL.Data result.
* In the right window, select version 6.10.6, and click Install.
* In the file : "appsettings.json", a connection object was added. The "DefaultConnection" string must be updated accordingly with the correct port number, database name, username, password, etc. 
* Official Link: https://www.nuget.org/packages/MySql.Data/6.10.6
* Exact connection parameters to be provided by Sarmad. Do not post password in Wiki !	

4. Install the NewtonSoft Json.Net v11.0.1 Library (for receiving and sending Json serialized objects)
* This is done in Visual Studio the same way as in step 3 for the MySQL.Data Library.
* https://www.newtonsoft.com/json

5. Install Postman (API Development Tool, any version as this is not part of the system)
* https://www.getpostman.com/

6. Deploying the Web API on a server:
* Steps TBD.

### Web-Server:
1. Install ASP.NET Core 2.0 framework.
2. Install IDE of choice (visual studio preferred, but Jetbrains Rider also usable for mac operating systems).
3. Build the project using the the ASP.NET Core 2.0 framework.
4. Run the built WebServer.dll

### Front-end:
* IDE: Install WebStorm by JetBrains (v2017.3.4)
* Browser: Install Google Chrome (same version to be used by client, view Architecture Page for version and link)

### Database:

Install MySql from the instructions in the following youtube video:
 - https://www.youtube.com/watch?v=WuBcTJnIuzo&t=1100s
 - https://dev.mysql.com/downloads/windows/installer/5.7.html

Name of Database: jetson


### Image Recognition System:

The Jetson TX2 Board was packaged for us by the graduate student of the client with all the necessary Python packages and model files required to launch the image recognition sequence. The following must still be done however:

1. Clone "Model Streamer" Bitbucket repository somewhere on the file system.
2. Modify the repositories config file located inside `mlrunners/config/test/tf_objdet_on_vid.json` to include a section at the root of the JSON file containing the following:

```json
"stats_sender_params": {
    "comment": "Location of the web server",
    "destination_address": "http://x.x.x.x:port",
    "comment": "Camera key identifying the camera under the system",
    "camera_key": "XXXYYYYZZZ",
    "comment": "API Key authenticating the sender",
    "api_key": "XXXYYYYZZZ"
}
```

3. Run the ``run.sh`` file located on the board's desktop

### Training Environment: 
We have built a facade that the embedded system will need to comply with in order to integrate with the other modules. In the first phase of the development, a stub filling out the role of the embedded system will be used to send fake camera footage data to the back end so that the rest of the system can be developed without being held up by the development progress of the embedded system.

To work on the stub of the embedded system, the following development is recommended:

1. Install Python 2.7

2. Install Intellij Ultimate 2017.3 and up

### MySQL server tunnelling:
To use the deployed sql server as if it was installed on your computer, it would require tunnelling.

Once tunnel is open, it would act as if the mysql server was running on 127.0.0.1:3307

#### Windows:
http://realprogrammers.com/how_to/set_up_an_ssh_tunnel_with_putty.html

Setup config for SSH tunnel in Putty

1.Select "Session" in the menu on the left.

2.Fill in the information needed.
- Hostname: 159.65.229.209
- port: 22
- Saved Sessions: type in a name to remember for yourself. e.g. Jetson-Server

3.In the left menu, select "SSH" to open up another list, and select "Tunnels"

4.Fill in info.
-Source Port: (The port you want to use on your computer, can be anything <b>Recommend</b> using 3307 to not interfere with a local mysql server if you have one)
-Destination: 127.0.0.1:3306

5.Click "ADD"

6.Go back to "Sessions" and click save.

##### Opening Tunnel

Load your session info from putty by clicking the session name and press load.

Go to SSH > Tunnels and click open. Enter login info as requested. Keep session open to keep the tunnel open.

#### Linux or MacOS

Command line enter the following:

ssh -L 3307:127.0.0.1:3306 jetson@159.65.229.209 -N
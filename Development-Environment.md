## Purpose of page
On this page will be listed all the steps new developers will need to go through to setup up their own development environment.

## Summary
There are multiple components making up the system. Each of these components will likely be developed separately with the use of stubs and integrated together once the development of each piece has reached a workable state.

## Detailed Instructions

Work in Progress
## Web API as a Back-end:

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

4. Install Postman (API Development Tool, any version as this is not part of the system)
* https://www.getpostman.com/

5. Deploying the Web API on a server:
* Steps TBD.

## Front-end:

PLEASE FILL UP


## Database:

PLEASE FILL UP

## Embedded System:

PLEASE FILL UP

## Training Environment: 

PLEASE FILL UP
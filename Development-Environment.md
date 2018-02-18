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

2. Install ASP.Net Core 2.0 Framework (Framework used by this component)
* https://www.microsoft.com/net/download/windows (Runtime v2.0.5)

3. Install MySQL.Data Library for Web API to MySQL Database communication
* Open the .Net Command Line Interface and use the following command : *dotnet add package MySql.Data --version 6.10.6*
* https://www.nuget.org/packages/MySql.Data/6.10.6	
* Connection to MySQL Database: Steps TBD

4. Install Postman (API Development Tool, any version as this is not part of the system)
* https://www.getpostman.com/

5. Deploying the Web API on a server:
* Steps TBD.

## Front-end:




## Database:



## Embedded System:

We have built a facade that the embedded system will need to comply with in order to integrate with the other modules. In the first phase of the development, a stub filling out the role of the embedded system will be used to send fake camera footage data to the back end so that the rest of the system can be developed without being held up by the development progress of the embedded system.

To work on the stub of the embedded system, the following development is recommended:

1. Install Python 2.7

2. Install Intellij Ultimate 2017.3 and up


## Training Environment: 
# Deployment Steps: CentOS 7

Reference: https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-2.1&tabs=aspnetcore2x

### Install Git

> yum install git

### Clone the Project Repository

> git clone https://github.com/Loriko/project_jetson.git

### Install Wget

> yum install wget

### Install .Net Core 2.0 Runtime

> sudo rpm -Uvh https://packages.microsoft.com/config/rhel/7/packages-microsoft-prod.rpm  
> sudo yum update  
> sudo yum install libunwind libicu  
> sudo yum install dotnet-hosting-2.0.9  

### Install .NET 2.1 SDK

> sudo yum install dotnet-sdk-2.1

### Publish the project

From the development environment (i.e. your computer) or anywhere that has the project and .Net Core SDK installed,
 
> cd <jetson_project>/BackEnd/BackEndServer  
> dotnet publish  

Copy the published folder to another location

> cp -r <project_dir>/Backend/BackEndServer/bin/Debug/netcoreapp2.0/publish/ /home/az-user/publish/  

Change the database credentials and email password to the correct values.  
> sudo vi /home/az-user/publish/appsettings.Release.json  

### Install supervisord to keep the application running. 

> sudo yum install supervisord  
> sudo vi /etc/supervisord.conf  

#Add the following:  
```
[program:BackEndServer]  
command=/usr/bin/dotnet BackEndServer.dll  
directory=_<directory to the published folder>_ e.g. /home/az-user/publish  
autostart=true  
autorestart=true  
stderr_logfile=/var/log/dotnet.err.log  
stdout_logfile=/var/log/dotnet.out.log  
environment=ASPNETCORE_ENVIRONMENT=Release  
stopsignal=INT  
[supervisord]  
[supervisorctl]
```

### Install MySQL

> wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm  
> sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm  
> yum update 

> yum install mysql-server 

> sudo systemctl start mysqld

### Initialize MySQL with the schema and Initial Data

> mysql -u root < PATH TO JETSON_SCHEMA SQL FILE  
> mysql -u root jetson <  PATH_TO_JETSON_INITIAL_DATA_SQL_FILE  

### Change MySQL to not use case sensitive tablenames

> sudo vi /etc/my.cnf  

Under the [mysqld] header, add `lower_case_table_names = 1`  
Save and restart mysql
> sudo systemctl restart mysqld  

### Change SeLinux rules to allow nginx to connect to the application.
> setsebool -P httpd_can_network_connect 1  

### Everything should now be complete and ready to start up
> sudo systemctl start mysqld  
> sudo systemctl start supervisord  
> sudo systemctl start nginx
# Deployment Steps: CentOS 7

Reference: https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-2.1&tabs=aspnetcore2x

### Set Timezone to EST
> timedatectl set-timezone 'America/Toronto'

### Install Git

> yum install git

### Clone the Project Repository

> git clone https://github.com/Loriko/project_jetson.git

### Install Wget

> yum install wget

### Install .NET 2.1 SDK

> sudo yum install dotnet-sdk-2.1

### Install Supervisord

> easy_install supervisor

### Install MySQL

> wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm  
> sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm  
> yum update 

> yum install mysql-server 

> sudo systemctl start mysqld

### Publish the project

From the development environment (i.e. your computer) or anywhere that has the project and .Net Core SDK installed,
 
> cd <jetson_project>/BackEnd/BackEndServer  
> dotnet publish  

Copy the published folder to another location

> cp -r <project_dir>/Backend/BackEndServer/bin/Debug/netcoreapp2.0/publish/ /home/az-user/publish/  

Change the database credentials and email password to the correct values.  
> sudo vi /home/az-user/publish/appsettings.Release.json  

### Configure supervisord

> sudo vi /etc/supervisord.conf  

Add the following:  
```
[unix_http_server]
file=/tmp/supervisor.sock   ; the path to the socket file
[supervisord]
logfile=/tmp/supervisord.log ; main log file; default $CWD/supervisord.log
loglevel=info                ; log level; default info; others: debug,warn,trace
minprocs=200           
[program:BackEndServer]  
command=/usr/bin/dotnet BackEndServer.dll  
directory=/root/publish ; repository where published project is located
autostart=true  
autorestart=true  
stderr_logfile=/var/log/dotnet.err.log  
stdout_logfile=/var/log/dotnet.out.log  
environment=ASPNETCORE_ENVIRONMENT=Release,ASPNETCORE_URLS="http://*:80/"
stopsignal=INT  
[supervisorctl]
serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket
```

Make sure the directory option of the [program:BackEndServer] section refers to a valid path to a published BackEndServer repository.

### Initialize MySQL with the schema and Initial Data

> mysql -u root < "ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';"
> mysql -u root < PATH TO JETSON_SCHEMA SQL FILE  
> mysql -u root jetson <  PATH_TO_JETSON_INITIAL_DATA_SQL_FILE

### Set MySQL password to match whatever password is specified in the connection string in the config file: publish/appsettings.Release.json

> SET PASSWORD FOR 'root'@'localhost' = PASSWORD('password');

### Change MySQL to not use case sensitive tablenames

> sudo vi /etc/my.cnf  

Under the [mysqld] header, add `lower_case_table_names = 1`  
Save and restart mysql
> sudo systemctl restart mysqld  

### Change SeLinux rules to allow nginx to connect to the application.
> setsebool -P httpd_can_network_connect 1  

### Turn on Release Mode
> export ASPNETCORE_ENVIRONMENT=Release

### Everything should now be complete and ready to start up
> sudo systemctl start mysqld  
> sudo supervisord  
> sudo systemctl start nginx
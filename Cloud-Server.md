# Deployment Steps: CentOS 7

Reference: https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?view=aspnetcore-2.1&tabs=aspnetcore2x

### Install .Net Core 2.0 Runtime

> sudo rpm -Uvh https://packages.microsoft.com/config/rhel/7/packages-microsoft-prod.rpm  
> sudo yum update  
> sudo yum install libunwind libicu  
> sudo yum install dotnet-hosting-2.0.9  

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
  
  
  


# MySQL server tunnelling:
To use the sql server as if it was installed on your computer, it would require tunneling.

Once tunnel is open, it would act as if the mysql server was running on 127.0.0.1:3307

## Windows:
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

<b>Opening Tunnel</b>

Load your session info from putty by clicking the session name and press load.

Go to SSH > Tunnels and click open. Enter login info as requested. Keep session open to keep the tunnel open.

## Linux or MacOS

Command line enter the following:

ssh -L 3307:127.0.0.1:3306 jetson@159.65.229.209 -N

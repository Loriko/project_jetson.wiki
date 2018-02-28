# Deployment Server
This will be our server running in cloud. It is currently being hosted from my account on digital ocean.
The server specs can be resized if it is not enough for our use.
## Configuration
Os: Ubuntu 16.04
Ram: 1GB
CPU: 1 cpu core
IP Address: 159.65.229.209

Connecting to the server from windows: 
- Install putty to ssh into the server
- When prompted, enter username and password

Linux or MacOS
On the command line enter the following command

- ssh jetson@159.65.229.209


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

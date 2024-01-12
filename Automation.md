# Linux

There are two ways I would recommend to automate running cf-dyn-ip-updater on Linux.  I will describe each one below.

## Running in crontab:

You can run the program in the crontab of any user with execute permissions to the file and write permissions to the directory.  
I would recommend running this in the root crontab to prevent issues but if you are experienced in Linux and wish to use another user by all means do it!  I will be using the root crontab here.

We first need to create a simple shell script named `cf-dyn-ip-updater.sh` in the directory where you installed cf-dyn-ip-updater:  
I use nano but feel free to use what ever text editor you like.

`#!/bin/sh`  
`cd /opt/cf-dyn-updater`  # Use whatever directory you have the cf-dyn-ip-updater files located in  
`python3 cf-dyn-ip-updater.py`  # You may need to change this depending on how you have python3 setup

Next we edit our crontab:  
`sudo crontab -e`

Add the following line:  
`0 */2 * * *    /opt/cf-dyn-updater/cf-dyn-ip-updater.sh >/dev/null 2>&1`

I will explain this line for those not familiar with crontab and you can modify it as you see fit.  You can run man crontab or do a google search to find out more about the values that can be configured.  
0 = at 0 minutes - Script runs at the 0 minute mark  
\*/2 = at every hour divided by two which equals every 30 minutes  
\* = every day of the month  
\* = every month  
\* = every day of the week  
/opt/cf-dyn-updater/cf-dyn-ip-updater.sh = the command we are executing  
\>/dev/null 2>&1 = redirect output into a "null" device, so basically discard it

When finished exit crontab and be sure you save it and Viola!, cron should now run the cf-dyn-ip-updater every 30 minutes.

I will answer a quick question that you may think of - why not use `/bin/python3 /opt/cf-dyn-updater/cf-dyn-ip-updater.py` instead of `/opt/cf-updater/cf-dyn-ip-updater.sh`?  I cannot give a full techincal explaination on the reasons but I have messed around enough that I find running python scripts directly from crontab causes all kinds of issues, from $PATH issues to import issues.  Suffice it to say, I typically just create a shell script to run python from crontab and I almost never have issues.  Feel free to play around with the crontab config; don't let my bad experiences persuade you from experimenting!  


## Running as a daemon:

Running the program as a daemon has some advantages over cron.  First, the daemon system (systemctl) handles the program starting, stopping, and monitoring.  Second, it is easier to control the user running the program.  Third, if there are issues the systemd logs can provide additional information about errors.  

First we create the service file named `cf-dyn-ip-updater.service`:

`[Unit]`  
`Description=Cloudflare DNS Dynamic IP Updater`  
  
`[Service]`  
`User=root`  
`Group=root`  
`ExecStart=/bin/python3 /opt/cf-dyn-updater/cf-dyn-ip-updater.py`  
`ExecStop=/usr/bin/7days-server stop`  
`KillMode=none`  
`Restart=always`  
`RestartSec=120`  
`Type=simple`  
  
`[Install]`  
`WantedBy=multi-user.target`  
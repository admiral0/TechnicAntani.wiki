This document assumes you run a debian wheezy server and are logged as root in ssh.  

## Installing dependencies
`apt-get install nginx python-flup python-django python-imaging`

## Preparing user
`adduser antani`
That shall create /home/antani

## Downloading the code
You can read instructions for downloading a release [here](https://github.com/AntaniCraft/TechnicAntani/wiki/Releases) or download bleeding edge code. Downloading bleeding edge is as easy as `git clone http://github.com/AntaniCraft/TechnicAntani.git`.

## Creating repo Directory
`cd ~` Enter home directory  
`mkdir repo` Create repo directory  
`chmod ago+rx repo` Give read permissions to everybody  

## Editing settings
Please refer to [this section](https://github.com/AntaniCraft/TechnicAntani/wiki/Editing-Settings#production).
An almost finished config file is in TechnicAntani/deploy directory
Create database tables and create admin user:  
`cd ~/TechnicAntani; python manage.py syncdb`

## Configuring nginx
**You need to perform these steps as _root_.**
`cp /home/antani/TechnicAntani/deploy/technicantaninginx /etc/nginx/sites-available/technicantani`  
Edit _/etc/nginx/sites-available/technicantani_ to set domain  
`ln -sv /etc/nginx/sites-available/technicantani /etc/nginx/sites-enabled/technicantani`

## Enabling daemons at startup
`cp /home/antani/TechnicAntani/deploy/technicantani /etc/init.d`  
The following two commands enable nginx and technicantani start at boot.
`update-rc.d nginx defaults` # It should already be enabled, but it's better to be 100% sure  
`update-rc.d technicantani defaults`
`/etc/init.d/nginx start` and `/etc/init.d/technicantani start` - Start the service

## DONE!
You are done. As soon as you log in, go to settings page and configure TechnicAntani.

You now are almost ready to use it. [First Run](https://github.com/AntaniCraft/TechnicAntani/wiki/First-Run)
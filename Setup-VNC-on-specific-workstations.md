# VNC Setup on FNNDSC Linux workstations

## Abstract

This page contains detailed instructions on setting up VNC services on relevant FNNDSC Linux workstations.

## Reference

For the most part, the instructions below were lifted from [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04)

Please consult that page for more detail. This document covers some distillations and little by way of explanation.

## Initial steps

Perform an update and upgrade

```
sudo apt update
sudo apt upgrade
sudo bash
```

To install `xfce4`:

```
apt install xfce4 xfce4-*
```

and for `mate`:

```
apt install ubuntu-mate*
```

## Install the VNC server

Use tigervnc

```
sudo apt install tigervnc-*
```

Or RealVNC

```
sudo apt install tightvncserver
```

You can choose which vncserver to use with `update-alternatives`

```
sudo update-alternatives --config vncserver
```

Anecdotally, `tigervnc` seems to offer the best results with `mate` desktop. 

## Create a local user 

If necessary, create a local user to shadow the network user. Use `sudo adduser` and remember to edit `vipw` post creation to synchronize the local and network user UIDs. Then, make sure to `chown` the created home directory

```
# set the localUserName
LUN=<someName> # LUN=rudolph 

# set the networkUserName
NUM=<someName> # NUM=rudolphpienaar

# get the network user UID
NID=$(id -u $NUM)

# now create a local user in the FNNDSC GID
sudo adduser --gid 1102 $LUN

# edit the passwd file and update the local user UID 
sudo sed -i -e "s/^\($LUN:[^:]\):[0-9]*/\1:$NID/" /etc/passwd

#  finally, set the home dir ownership
sudo chown -R $LUN:1102 /home/$LUN
```

## Run a server as the final user, create a password

Having created the local user, do

```
sudo su - $LUN
vncserver :1
# set password to 'fnndsc1234'
# use 'n' for view-only passwd
```

Kill server, if necessary

```
vncserver -kill :1
```

Use the following for `~/.vnc/xstartup`:

```
#!/bin/sh

# Uncomment the following two lines for normal desktop:
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

mate-session &

[ -x /etc/vnc/xstartup ] && exec /etc/vnc/xstartup
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
xsetroot -solid grey
vncconfig -iconic &
x-terminal-emulator -geometry 80x24+10+10 -ls -title "$VNCDESKTOP Desktop" &
```

Set script as executable

```
chmod 755 ~/.vnc/xstartup
``` 

## Quick 'n Dirty test

Test as the local user:

```
vncserver :1 -geometry 1920x1080 -depth 24 -localhost no
```

and connect to the service from remote client (client connection is beyond the scope of this document).

## Setup a VNC service

Edit the following file

```
sudo vim /etc/systemd/system/vncserver@.service
```

with, for example (note importantly that this is for a *local* user, not the network user):

```
[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=rudolph
Group=fnndsc
WorkingDirectory=/home/rudolph

PIDFile=/home/rudolph/.vnc/%H:%i.pid
ExecStartPre=-/usr/bin/vncserver -kill :%i > /dev/null 2>&1
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1920x1080 :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```
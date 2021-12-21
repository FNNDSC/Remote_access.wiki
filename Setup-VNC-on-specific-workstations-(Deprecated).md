# Deprecation Notice

These instructions are known to cause bugs and headaches.

See instead: https://github.com/FNNDSC/Remote_access/wiki/VNC-Setup

Reasons why it's bad:

- creation of local user account to run VNC
- shadowing of network user's UID
- direct editing of `/etc/passwd`
- confusion about `$HOME`

# VNC Setup on FNNDSC Linux workstations

## Abstract

This page contains detailed instructions on setting up VNC services on relevant FNNDSC Linux workstations.

## Reference

For the most part, the instructions below were lifted from [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-vnc-on-ubuntu-18-04)

Please consult that page for more detail. This document covers some distillations and little by way of explanation.

## How to read this document

The commands to `type` into a terminal are presented in a code block

```
# like this
someCommand --with flags
```

Commands appear inline, `like this` are *not* supposed to be typed into a terminal but are presented for illustrative purposes.

## Initial steps

First, on the target Linux host, perform an `update` and `upgrade`. The assumption is that the user you have used to log into the Linux host has `sudo` privilege. In all cases, the `toor` user on each Linux host has this privilege and it is recommended to use that user. So, to do this on host `titan` for example,

```
ssh toor@titan
```

and then 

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

Anecdotally, `tigervnc` seems to offer the best results with `mate` desktop. It is highly recommended to use `tigervnc`.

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
# I typically use ${LUN}1234 as the password, i.e. 'rudolph1234'
# but 'fnndsc1234' is also acceptable. 
sudo adduser --gid 1102 $LUN

# edit the passwd file and update the local user UID 
sudo sed -i -e "s/^\($LUN:[^:]\):[0-9]*/\1:$NID/" /etc/passwd

#  finally, set the home dir ownership
sudo chown -R $LUN:1102 /home/$LUN
```

And for completeness sake, also do

```
sudo su - $LUN
cp /net/pangea/home/rudolph/.bash* .
cp /net/pangea/home/rudolph/.vim* .
cp /net/pangea/home/rudolph/.git* .
cp /net/pangea/home/rudolph/.ls* .
ln -s /neuro/arch .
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

*IT IS USUALLY OK TO END THE PROCESS HERE!*

The following _Setup a VNC service to start at boot_  is optional. Feel free to skip ahead to _Connecting to service_.

## Setup a VNC service to start at boot

### Create a service file

A helper script has been created, `vnc_serviceCreate.sh`, that when run with appropriate flags will create a template script. 

Note, that on some machines the core group, `1102`, is called `grantlab` on others, `fnndsc`. Be sure to determine the correct group name for the machine you are on. Do a 

```
id --name -g $LUN
```

For a local user, $LUN, do

```
vnc_serviceCreate.sh -H /home/$LUN -U $LUN -g $(id --name -g $LUN)
```

Copy the result text file into your clipboard. Usually this means just selecting it in the terminal. Now

```
sudo vim /etc/systemd/system/vncserver@.service
```

and paste the clipboard contents.

### Enable the service

Next, make the system aware of the new unit file.

```
sudo systemctl daemon-reload
```

Enable the unit file.

```
sudo systemctl enable vncserver@1.service
```

The `1` following the @ sign signifies which display number the service should appear over, in this case the default `:1` 

### Start the service

Then start it as you would start any other systemd service.

```
sudo systemctl start vncserver@1
```

You can verify that it started with this command:

```
sudo systemctl status vncserver@1
```

## Connecting to service

To connect to the service is highly dependent on the client environment. Once you've connected to the client, also open a terminal in the client VNC session, then, for a network user name of say 'rudolphpienaar'

```
cd ~/Desktop
ln -s /neuro/users/rudolphpienaar .
```

Obviously use the correct network user in the above.


### VPN

In most case for the FNNDSC, assume that users can VPN in. Then, from their local client, they simply need to VNC to whatever the Linux host is and the port, `590X` where `X` is the `:X` specified to the server. In most cases this will be `1`, so `5901`.

So, to connect to a VNC service on `pangea` that was started with a `:1`

```
xtightvncviewer pangea.tch.harvard.edu::5901
```

### ssh tunnels

Using ssh tunnels is faster and more reliable than VPN and for advanced use. Setting up these tunnels is beyond the scope of this document, but assuming that a tunnel has been setup from the client machine such that

```
client:25901 ---> FNNDSC_linux_machine:5901
```

simply do

```
xtightvncviewer localhost::25901
```

## Troubleshoot

Sometimes the `systemctl` might not work. In that case, as the end user, simply start the service in a terminal manually:

```
vncserver :1 -geometry 1920x1080 -depth 24 -localhost no
```

and just exit the terminal. The service will keep running.

_-30-_
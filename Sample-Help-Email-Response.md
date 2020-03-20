# Sample Help Email Response

## Abstract

This page contains a simple email help response to use when notifying a user that the VNC server is setup on a specific machine.

## Response

```
Dear <whomEver>

We are happy to report that the VNC server setup for user <user> on Linux host <yourLinuxHost> is complete! Please follow the instructions in this email and feel free to contact `dev@babymri.org` for more help if needed. For the purposes of this email we will assume that "home" computer is the client computer from which you are accessing your Linux workstation.

These instructions are a bit verbose, so the "Too Long; Didn't Read", aka TL;DR:

*******************************
1. VPN into BCH
2. Point your local VNCviewer to your Linux host on port 5901.
*******************************

The Detailed Instructions:

STEPS:

1. VPN into BCH

Typically this is done via a browser connecting to

    https://vpn.childrens.harvard.edu

and using the grid card to setup a VPN.

2. Make sure your client computer can actually "see" your Linux computer.

This is important. If your VPN isn't fully working then VNC won't work. The best/easiest way to test this is to open a "terminal" on your home computer and see if you can "ping" your Linux computer. .

WINDOWS:
* Press <win>r and type 'cmd' (w/o the quotes).

MAC/LINUX
* MAC: Hit <cmd><space> and type "terminal"
* Linux: Hit <start> (or <win>) (or <alt><f2>) and type "terminal"

In all cases, type

        ping <yourLinuxHost>.tch.harvard.edu

If all working, you should see ping results. Press <ctrl>c to break out.

IF YOU DON'T GET A RESPONSE TO PING, STOP. At this stage VNC won't work. Let us know, but VPN issues are handled by BCH IT support.

3. Connect your VNC viewer

Open your vnc client and point it to

        <yourLinuxHost>.tch.harvard.edu:5901

password is 'fnndsc1234'.

Note, do NOT open a browser and type a URL

     (DON'T DO THIS) http://<yourLinuxHost>.tch.harvard.edu:5901

Use your VNC viewer. Obviously there are a thousand and one viewers out there. We can't provide instructions for all. But all have the same idea:

3a. The "host" you connect to is: <yourLinuxHost>.tch.harvard.edu
3b. The "port" you connect to is: 5091

In some cases you specify this all in one line

    <yourLinuxHost>.tch.harvard.edu:5901

sometimes, for some viewers, this is a double "::"

    <yourLinuxHost>.tch.harvard.edu::5901

We have tested and verified this works on <yourLinuxHost>, so as always please let us know if you have problems.

```
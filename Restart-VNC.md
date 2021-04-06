# Restart "stuck" VNC

## Abstract
This page documents some instructions on how to restart a "stuck" VNC session, usually presenting with an additional login dialog box.

## Use case

Sometimes, a VNC session to a remote machine will open up with what looks like the login screen to the computer. In this case, the session also seems to disregard any password unlocks.

## Probable cause

This is often the result of a VNC session that has the screensaver enabled. It is a good idea to disable the screensaver and lockscreen of the VNC session. These are not necessary at all.

### Disable screensaver and lockscreen

Assuming a working VNC session, and a `mate` desktop environment (the default for FNNDSC VNC sessions), hit the `Menu` on the top left of the session screen (note in some environments it might say `Applications`). In either case, select the `Control Center` from the drop down.

In the `Control Center`, in the `Filter` text input box, type `screensaver`, and choose the resulting configuration component.

In the `Screensaver Preferences`, set the `Screensaver theme:` to `Blank screen` and make sure the `Activate screensaver when computer is idle` is OFF, and that the `Lock screen when the screensaver is active` is also OFF.

## How to restart my VNC session
If your VNC session is showing the "locked" behavior, you need to restart your session. First make sure you are VPN'd into the BCH. Then, on your home computer, in a terminal, do

```
ssh you@yourcomputer  # Obviously use your local name 
                      # and your computer name here.
                      # Note in some cases you need to
                      # type:
ssh you@yourcomputer.tch.harvard.edu
```

Once you have ssh'd in, kill and restart the VNC server:

```
vncserver -list     # take note of which display it's running on
vncserver -kill :1  # example, if display is :1
```

and then restart it:

```
vncserver -localhost no
```

Fun fact... see the `-geometry 1920x1080`? If you want, you can set the "size" of the desktop by just using different dimensions there.

## Final notes
Our suspicion for this behavior stems from a slight mismatch between the desktop environment for VNC, `mate` and the login session for the computer.

## Ends
This ends this page:

_-30-_


```


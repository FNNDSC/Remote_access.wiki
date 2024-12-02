# Abstract

VNC is a protocol for remote graphical desktop access. This page describes how to
run tigervncserver on a FNNDSC Linux workstation as a FNNDSC network account.

# TL;DR

```bash
sudo apt install -y tigervnc-standalone-server
sudo apt install -y xfce4 xfce4-terminal thunar
mkdir ~/.vnc
cat > ~/.vnc/xstartup << EOF
#!/bin/sh
export XKL_XMODMAP_DISABLE=1
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
exec dbus-launch startxfce4 &
vncconfig -iconic &
EOF
chmod +x ~/.vnc/xstartup
vncserver -localhost no
```

# TL;DR #2
Updated with tests on Ubuntu 24 (RP).

Seems that `vncserver` had hard-to-debug issues when trying on an Ubuntu 24 machine. The `tighervnc-standalone-server` is still applicable, but start the server with:

```bash
tigervncserver -xstartup /usr/bin/gnome-session \
               -SecurityTypes VncAuth,TLSVnc \
               -geometry 1920x1200 -localhost no :2

# [-xstartup]
#   GNOME : /usr/bin/gnome-session
#   GNOME Classic : /usr/bin/gnome-session-classic
#   KDE : /usr/bin/startplasma-x11
#   Cinnamon : /usr/bin/cinnamon-session
#   MATE : /usr/bin/mate-session
#   Xfce : /usr/bin/startxfce4
#   LXDE : /usr/bin/startlxde
#   LXQt : /usr/bin/startlxqt
# [-geometry] : specify screen resolution
# [-localhost] : [no] means vncserver listens all
# [:1] : specify display number, [1] means vncserver listens 5901 port

```


# Setup

## Installation

```bash
sudo apt install tigervnc-standalone-server
```

## Background

These files will be created by you:

- `~/.vnc` is a folder for configuration files
- `~/.vnc/passwd` is an obfuscated password, created on first run of `vncserver`
- `~/.vnc/xstartup` runs in the virtual X server, and starts the desktop environment.
- `~/.vnc/*.log` is the log

## Instructions

1. Create the directory.

```bash
mkdir ~/.vnc
```

2. Create the file `~/.vnc/xstartup`.

```sh
#!/bin/sh

# avoid keyboard mis-mapping, ref
# https://wiki.parabola.nu/TightVNC#The_xstartup_File
export XKL_XMODMAP_DISABLE=1
# start a new dbus
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS

# fallback background color in case DE does not work
#xsetroot -solid "Dark Olive Green"

# Desktop environment
exec dbus-launch startxfce4 &

# show vnc client options
vncconfig -iconic &
# start some nice programs
#xfce4-terminal &
```

Its contents will be different depending on which desktop environment you want.

3. Mark `xstartup` as executable

```bash
chmod +x ~/.vnc/xstartup
```

### XFCE

Install XFCE4. It's a lighter desktop environment than GNOME, saving you precious network bandwidth.

```bash
sudo apt install -y xfce4 xfce4-terminal thunar
```

### GNOME

In `~/.vnc/xstartup` replace `exec dbus-launch startxfce4` with `gnome-shell --x11`.

Additional flags `gnome-shell --x11 --replace --sm-disable` might help, though it is not needed. You can also set `--mode`, e.g. `--mode=pop` or `--mode=ubuntu`. See `gnome-shell --list-modes`

Other tutorials you might find online will tell you to use `gnome-session`, however it does not work.

# Start VNC

On the first run, `vncserver` will ask you for a password.

Simply run the command

```bash
vncserver -localhost no
```

 Example output below running on host `shaka` as user `jennings.zhang`:

```bash
$> vncserver -localhost no

New 'shaka.tch.harvard.edu:1 (jennings.zhang)' desktop at :1 on machine shaka.tch.harvard.edu

Starting applications specified in /neuro/users/jennings.zhang/.vnc/xstartup
Log file is /neuro/users/jennings.zhang/.vnc/shaka.tch.harvard.edu:1.log
```

By default, the display number is `:1` and the server listens on `5901`. These will be different if either the display or port are already taken (in the case where multiple VNC servers are running for multiple users). The log file will report which port is used.

```
$> tac ~/.vnc/shaka.tch.harvard.edu\:1.log | grep -m 1 port
 vncext:      Listening for VNC connections on all interface(s), port 5901
```

# Client

Any VNC client should work. `xtigervncviewer` is best supported.

![tigervncviewer](https://user-images.githubusercontent.com/20404439/85556800-3213e100-b5f5-11ea-8d04-9224c0891710.png)

# Advanced

## Display Quality

The display size should resize automatically to match the `xtigervncviewer` window.
It can also be set manually using `vncserver -geometry 1400x900`

Lowering the color depth might further improve performance. `vncserver -depth 8`

## SSH Tunnel

VNC itself is not secure, so the best practice is to use SSH tunnels.

1. Omit the option `-localhost no`
2. SSH tunnel `ssh -N -L localhost:5901:localhost:5901 shaka`

Since we are using a better security measure anyways, let's skip the VNC password altogether.

```bash
vncserver -SecurityTypes none
```

## Log Out

Make sure the command to start your desktop environment (`exec dbus-launch startxfce4`) is the last line of `~/.vnc/xstartup`, and that it is set to run as a foreground process (doesn't have `&` at the end).

```bash
vncserver -autokill
```

The `-autokill` option will tell tigervncserver to exit when `~/.vnc/xstartup` is done running.
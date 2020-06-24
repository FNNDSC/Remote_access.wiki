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

# Motivation

Current guide is messy.

https://github.com/FNNDSC/Remote_access/wiki/Setup-VNC-on-specific-workstations

Reasons why it's bad:

- creation of local user account to run VNC
- shadowing of network user's UID
- direct editing of `/etc/passwd`
- confusion about `$HOME`

tigervnc-standalone-server

# Installation

```bash
sudo apt install tigervnc-standalone-server
```

# Setup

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
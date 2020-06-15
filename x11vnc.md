**v11vnc** is under consideration as an alternative to TigerVNCServer.

# Introduction

The physical X display, i.e. connected to the desktop monitor on your office desk, is `:0`.

**TigerVNCServer** works by spawning additional X displays at `:1`, `:2`, `:3`, ...

**x11vnc** can attach on `:0`, sharing the physical display.

### The Problem With TigerVNCServer

TigerVNCServer cannot run as FNNDSC network (LDAP) user accounts. The workaround is to create a local user which shadows the network account's UID. This leads to permission bugs, especially with PolicyKit.
Moreover, users might get confused about their login name and `$HOME` folder.

### SDDM Over VNC Using x11vnc

Users would be able to login to their network user accounts from within a VNC connection. The desktop session would behave exactly as it would normally, circumventing any permission bugs that arise from local user UID shadowing.

### Drawbacks

- graphical settings cannot be changed directly (can't lower screen resolution of color depth to save bandwidth for better performance, screen refresh will be very choppy)
- only one user at a time (with a single X seat)
- someone at the office could simply turn on your desk monitor and see what you're doing (or move your mouse, hit the keyboard, ...)

# Installation

```bash
sudo apt install x11vnc
```

# Quickstart

SDDM's X session authorization file filename is unpredictable, so we have to `find` it under `/var/run/sddm/`.

```bash
x11vnc -display :0 -auth $(find /var/run/sddm/ -type f)
```

The process exits after the user logs in, or if weird X things happen.

# Configuration

## Screen Size

Change resolution and number of monitors in your desktop settings.

Whenever the screens change, `x11vnc` will crash. If a user has screen settings different from SDDM, then `x11vnc` will crash on login. It's not a big deal, just start `x11vnc` again.

## VNC Password

For security, see `man x11vnc` for how to use encrypted SSH port tunnels.

VNC passwords are not secure. Nonetheless, they will keep out non-technical users from unintentionally bothering you.

To set a password, e.g. `fnndsc1234`:

```bash
# somewhere to put configuration files
mkdir /etc/x11vnc
# create obfuscated password file
x11vnc -storepasswd 'fnndsc1234' /etc/x11vnc/passwd
```

Now the command will be:

```bash
x11vnc -display :0 -auth $(find /var/run/sddm/ -type f) -rfbauth /etc/x11vnc/passwd
```

## Fix Multiple SDDM X Authorization Files

Sometimes, there will be multiple files in `/var/run/sddm`. Not sure when this happens, but we will need to pick the right one.

Create the file `/usr/local/bin/x11vnc_wrapper.sh`:

```bash
#!/bin/bash

for sddm_auth in /var/run/sddm/\{*\}; do
  x11vnc -display :0 -auth $sddm_auth -rfbauth /etc/x11vnc/passwd
  # if user logs out, x11vnc will crash with exit code 3
  status=$?
  if [ "$status" = "3" ]; then
    status=0
  fi
  if [ "$status" = "0" ]; then
    break
  fi # if command was unsuccessful, then the loop tries the next one
done
exit $status
```

## Autostart

Create a systemd service `/etc/systemd/system/x11vnc.service`. In the example below, the service restarts itself two seconds after exit. It is limited to restarting 10 times per 5 minutes.

```env
[Unit]
Description=Jennings' workaroud for physical SDDM over VNC
Requires=sddm.service
After=sddm.service
StartLimitIntervalSec=300
StartLimitBurst=10

[Service]
Type=simple
ExecStart=/usr/local/bin/x11vnc_wrapper.sh
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
systemctl enable --now x11vnc
```

## Performance

Refresh rate is helplessly choppy. `-defer 100 -wait 100` might help, but not much. If you have cores to spare, try `-threads 2`.
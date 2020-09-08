# Useful troubleshooting strategies

## Abstract

This page was created to document typical/common computer access issues that people report and to help them to better diagnose issues. Hopefully this not only saves time in the whole "ask for help" cycle, but also helps people learn some useful tricks.

## Preliminaries

Remember to have VPN'd into the BCH network if you are working from off-site (i.e. home).

## Typical access issues

### I can't connect to `someComputer`

There are lots of ways to connect to a computer and lots of ways this might fail. The most basic troubleshooting thing you can try is first to determine if the computer is actually alive. 

#### █ █ ping ping ping!

The simplest tool for troubleshooting is ``ping``. You simply do a 

```bash
ping -c 4 whateverComputer
```

Of course, replace the text ``whateverComputer`` with the computer's name. The ``-c 4`` tells the ``ping`` program to send ``4`` "pings". If the computer is alive, then you should see

```bash
ping -c 4 chris-tmp.tch.harvard.edu
PING chris-tmp.tch.harvard.edu (10.36.149.74) 56(84) bytes of data. 
64 bytes from chris-tmp.tch.harvard.edu (10.36.149.74): icmp_seq=1 ttl=60 time=1.08 ms
64 bytes from chris-tmp.tch.harvard.edu (10.36.149.74): icmp_seq=2 ttl=60 time=1.07 ms
64 bytes from chris-tmp.tch.harvard.edu (10.36.149.74): icmp_seq=3 ttl=60 time=1.19 ms 
64 bytes from chris-tmp.tch.harvard.edu (10.36.149.74): icmp_seq=4 ttl=60 time=1.16 ms

--- chris-tmp.tch.harvard.edu ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 1.067/1.121/1.185/0.051 ms
```

If however, the ``ping`` fails (it will be obvious if it does), then the computer is pretty much dead to the network and by extension dead to the world. The only fix in this case is a physical reboot.

#### █ █ can ping, now ssh

If ``ping`` works, the next thing to try is ``ssh``. This actually logs you (securely) into the specific computer

```bash
ssh toor@pangea.tch.harvard.edu
```

which should prompt you for a password. Of course, in **your** case replace the ``toor`` and the ``pangea.tch.harvard.edu`` with your login name and the computer you are trying to access.

```bash
ssh toor@pangea.tch.harvard.edu
toor@pangea.tch.harvard.edu's password: 
Welcome to Pop!_OS 20.04 LTS (GNU/Linux 5.4.0-7642-generic x86_64)

 * Homepage: https://pop.system76.com
 * Support:  https://support.system76.com

```
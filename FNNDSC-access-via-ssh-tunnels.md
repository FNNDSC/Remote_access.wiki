# FNNDSC access via ssh tunnels

## Abstract

While VPN access to BCH is available and supported, in some instances, especially for Linux hosts at home, VPN support is spotty and slow.

## Access via ssh tunnels

This page describes an alternate way to access FNNDSC BCH Linux space using ssh tunnels maintained by the FNNDSC. Essentially, we access the FNNDSC via tunnels through an FNNDSC rack mounted server housed in the Harvard BioGRID.

## What should my "home" setup be?

The steps here work best on Linux or Mac clients. Windows can be made to work, but it is more complex and outside the scope of this page.

## How does it work?

### Logical overview

The FNNDSC maintains a network of reverse `ssh` tunnels from an internal FNNDSC Linux host back from the Harvard BioGRID machine. On the client side, you need to create forward tunnels from your home computer to the correct reverse ports on `xtal200`.

### Whoa... that sounds complex

It really isn't. Luckily you don't need to fully understand it to use it. Simply follow the steps below:

## Setup

### An account on `xtal200.harvard.edu`

First, the FNNDSC will create a login for you on the Harvard BioGRID machine, `xtal200.harvard.edu`. This machine has `ssh` access on port `22022`. In order to create this login, your `ssh` keys need to be supplied to an FNNDSC admin.

### Check out the FNNDSC scripts repo 

Now, on your home computer, check out the FNNDSC scripts repo:

```
cd ~/
mkdir arch
cd arch
git clone https://github.com/FNNDSC/scripts.git
``` 

Assuming that the `~/arch/scripts` directory is on your path, you simply do

```
mcheck-ssh-toBCHvia_crystal.bash
```

You will see a number of `ssh` tunnels being created.
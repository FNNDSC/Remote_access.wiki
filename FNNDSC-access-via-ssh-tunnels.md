# FNNDSC access via ssh tunnels

## Abstract

While VPN access to BCH is available and supported, it is far from "reliable" if you have Linux at home. Linux VPN support at BCH is spotty and slow, and as of writing BCH uses a vendor that seems to have no concept of supporting modern Ubuntu distros. This page describes an alternate way to access FNNDSC BCH Linux space using `ssh` tunnels maintained by the FNNDSC. Essentially, we access the FNNDSC via tunnels through an FNNDSC rack mounted server housed in the Harvard BioGRID.

For the most part, FNNDSC admins will do a lot of the background work and email you a tar archive of your FNNDSC `~/.ssh` directory. Simply unpack this tar file on your local Mac or Linux and you should in principle be good to go.

## TL;DR

* Request `ssh` tunnel access via email to `dev@babymri.org`.
* Typically an FNNDSC admin will get to you with a tarball of your FNNDSC `~/.ssh` dir and will have created an account for you on `xtal200.harvard.edu` using your FNNDSC network name and your FNNDSC `~/.ssh` dir.
* With this setup, you can checkout the FNNDSC github `scripts` repo, run `mcheck-ssh-toBCHvia_crystal.bash` and tunnels will automatically be created.
* Do an `ssh <you>@localhost:4215` to log into `pretoria.tch.harvard.edu` 

# Detail overview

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

In many cases, this will be done for you seamlessly by one of the FNNDSC admins simply unpacking your FNNDSC `~/.ssh` dir to a created account on `xtal200.harvard.edu`.

### Check out the FNNDSC scripts repo 

Now, on your home computer, check out the FNNDSC scripts repo:

```
cd ~/
mkdir arch
cd arch
git clone https://github.com/FNNDSC/scripts.git
``` 

This next line is important. You need to edit the script `mcheck-ssh-toBCHvia_crystal.bash` and replace all the text "rudolphpienaar" with your FNNDSC Linux login name. Usually this is simply <yourFirstName>.<yourLastName>.

Now, assuming that the `~/arch/scripts` directory is on your path, you simply do

```
mcheck-ssh-toBCHvia_crystal.bash
```

You will see a number of `ssh` tunnels being created. If you use the same `ssh` credentials at home, and on `xtal200` and on the FNNDSC, then the tunnels will all open without prompting you for any passwords. Contact the FNNDSDC admins for more information on passwordless `ssh`.

## Tunnels are up. Now what?

### Access FNNDSC hosts by `ssh` to a localhost port

With tunnels created, you can access FNNDSC machines by `ssh` to the appropriate `localhost` port. For example, to access the Linux host `pretoria`, do

```
# Obviously replace "you" with a valid username
ssh -X -p 4215 you@localhost 
```

For a full map of the reverse connections, consult the script `mcheck-ssh-crystal.bash`.

### Mount the remote `/neuro` tree to your local computer

This part is actually very cool. You can mount the FNNDSC `/neuro` tree to your local computer as if it were in the FNNDSC lab.

On Ubuntu, you need to

```
# Install sshfs... on Mac you can use homebrew or macports
sudo apt install sshfs

# Make a mount point for the FNNDSC /net
mkdir /net 

# And create a link.
# Note, this link will be dead in the beginning
ln -s /net/fnndsc.tch.harvard.edu/neuro  
```

Once `sshfs` has installed, you can mount the remote filesystem over the `ssh` tunnel. You will need to know your FNNDSC user id. Find this by `ssh`ing into an FNNDSC Linux computer and doing

```
id -u
```

```
# Replace the <UID> below with the number from the above command, and
# of course the "you" with your login name
sudo sshfs -o uid=<UID>,gid=1102,allow_other,port=4215 you@localhost:/net /net
```

Now, on your local home computer you can see the whole `/neuro` tree as though you were in the FNNDSC. Pretty cool.

# Ends

_-30-_

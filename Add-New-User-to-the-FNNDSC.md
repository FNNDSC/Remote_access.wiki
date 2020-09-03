# Add New User to the FNNDSC

## Abstract

This page documents the necessary steps to add a new user to the FNNDSC Linux (and MacOS) single sign on (SSO) login.

## Background

The FNNDSC uses an LDAP based login system to handle user logins into Linux and Mac computers in the FNNDSC. A `bash` script called `neuro-adduser.sh` is run as the `root` user on host `fnndsc.tch.harvard.edu` to add users. Running this script also sets the user password.

## Synchronization with BCH LDAP UNIX UIDs

BCH provides hospital wide LDAP services for access to BCH administered resources, such as the `e2` compute cluster. In order to make the experience of using BCH resources like `e2` as seamless as possible, FNNDSC LDAP users should have the *same* UID as BCH LDAP users.

### Obtain the BCH LDAP UID for a new user

To determine the BCH LDAP UID of user, say "John Doe" with BCH ID CH150151, log into the `e2` head node (this of course assumes that you have an `e2` login). For example, if your BCD id is CH137123, do

```
ssh ch137123@e2.tch.harvard.edu
```

Now, determine the UID of "John Doe":

```
id ch150151
```

which returns

```
uid=2120444(ch150151) gid=2000513(domain_users) groups=2000513(domain_users),2202204(rc_hpc)
```

The import field here is the `uid=2120444`.

## Create the new user in the FNNDSC LDAP with appropriate UID

Now, ssh into `fnndsc.tch.harvard.edu` as `root`:

```
ssh root@fnndsc.tch.harvard.edu
```

and run the new user script with an explicit flag for this UID:

```
neuro-adduser.sh -u john.doe -U 2120444 -g grantlab,chrisgp
```

If you need to reset the password of the user at some future point, simply rerun the script with a `-p` flag:

```
neuro-adduser.sh -u john.doe -U 2120444 -g grantlab,chrisgp -p
```

_-30-_




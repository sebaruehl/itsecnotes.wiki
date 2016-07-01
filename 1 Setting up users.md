<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Setting up users](#setting-up-users)
		- [Create new user](#create-new-user)
		- [Change password](#change-password)

<!-- /TOC -->

# Setting up users

### Create new user

```shell
$ sudo adduser newuser
```

This will also automatically create a new home directory for the specified new user.

### Change password

Change the password for the current user:

```shell
$ sudo passwd
```

Change the password for any user:
```shell
$ sudo passwd username
```

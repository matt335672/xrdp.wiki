# Introduction

Some deployments may find it useful to run a script when a user logs out.

One way to do this, is to take the startwm.sh script provided by your distribution and modify it so that a further script is called when the window manager process exits.

# Example - ?Ubuntu 20.04
This distribution has a `/etc/xrdp/startwm.sh` script which does the following:-
- Sets up the process environment from `/etc/profile`
- Sets up locale-specific environment variables
- `exec`s `/etc/X11/xsession` to start the desktop environment.

Currently there is no way for this script to call another script when the desktop environment actually exits.

We can provide the functionality in one of two ways:-
- Copy the distribution-provided `/etc/xrdp/startwm.sh` and modify it.
- Provide our own script which calls `/etc/xrdp/startwm.sh` and then calls another script on exit.

Depending on exactly what you want to do, one or other of the above will be preferable.

## Requirement
We want to call a global script `/usr/local/bin/xrdp_logout` when a user logs out.
Optionally, the user can supply an override for this script called `.xrdp_logout`.
The user should get a log of the logout process

## Implementation
- Copy `/etc/xrdp/startwm.sh` to `/etc/xrdp/startwm_and_logout.sh`, making sure it's executable:-
   ```bash
   $ sudo cp -p /etc/xrdp/startwm.sh /etc/xrdp/startwm_and_logout.sh
   ```
- Edit `/etc/xrdp/startwm_and_logout.sh`. The last two lines look like this:-
   ```bash
   test -x /etc/X11/Xsession && exec /etc/X11/Xsession
   exec /bin/sh /etc/X11/Xsession
   ```
- Remove these two lines and replace them with the following:-
   ```bash
   if test -x /etc/X11/Xsession; then
           /etc/X11/Xsession
   else
           /bin/sh /etc/X11/Xsession
   fi
   ```
   Then append the extra functionality:-
   ```bash
   USER_LOGOUT=$HOME/.xrdp_logout
   SYSTEM_LOGOUT=/usr/local/bin/xrdp_logout

   # Set up a log file if the data home directory is available
   test -z "$XDG_DATA_HOME" && XDG_DATA_HOME=$HOME/.local/share
   if test -d "$XDG_DATA_HOME"; then
           exec >"$XDG_DATA_HOME/xrdp/xrdp_logout_$DISPLAY.log" 2>&1
   fi

   if test -r $USER_LOGOUT; then
           if test -x $USER_LOGOUT; then
                   $USER_LOGOUT
           else
                   /bin/sh $USER_LOGOUT
           fi

   elif test -r $SYSTEM_LOGOUT; then
           if test -x $SYSTEM_LOGOUT; then
                   $SYSTEM_LOGOUT
           else
                   /bin/sh $SYSTEM_LOGOUT
           fi
   fi

   exit 0
   ```
- Edit `/etc/xrdp/sesman.ini`. Set `DefaultWindowManager=startwm_and_logout.sh`
- `sudo systemctl restart xrdp-sesman`


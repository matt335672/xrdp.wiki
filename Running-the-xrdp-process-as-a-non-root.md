# Introduction
## Scope
This information applies to version 0.9.13 of XRDP in a standard configuration with `xrdp` and `xrdp-sesman` daemons.

A default build and install of XRDP will run the `xrdp-sesman(8)` and `xrdp(8)` daemons as root. `xrdp-sesman` needs to run as root, as it is responsible for user session management. However, it is possible for the `xrdp` process to be run as a non-privileged user if the XRDP software is packaged appropriately. This reduces the damage which could be caused by an exploitable security flaw in `xrdp` at the expense of increased installation complexity.

## Previous work
The Debian package `xrdp` implements this functionality, and this Wiki page is more-or-less a summary of how it is done.

# Accesses required by the xrdp daemon
The `xrdp` daemon needs to be able to do the following of note:-
1. Listen on the TCP port configured in `/etc/rdp/xrdp.ini` (normally 3389). This does not normally need special privilege.
1. Access the server TLS certificate
1. [Write to the log file](#write_to_the_log_file)
2. (if not run in the foreground) [Create the PID file](#create_the_pid_file)
3. Connect to `xrdp-sesman` to authenticate the user.
4. (following authentication) Connect to the `xrdp-chansrv(8)` process running inside the user session.
5. (following authentication) Connect to the X backend (Xvnc or Xorg) process.

## Write to the log file
The log file is configured in `/etc/rdp/xrdp.ini`. A path can be specified for this, but if one is not, the path defaults to `${localstatedir}/log`, where `${localstatedir}` is configured at compile time.

## Create the PID file
The PID file is written in the directory `${localstatedir}/run`, where `${localstatedir}` is configured at compile time.

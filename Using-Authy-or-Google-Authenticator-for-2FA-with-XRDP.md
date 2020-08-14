# Introduction
This page details how to use Authy or Google Authenticator to provide a second factor when logging in to an xrdp system.

## Audience
However it is assumed that the reader is aware of what two-factor (or multi-factor) authentication is, and why it is becoming increasingly important.
An effort has been made to explain other concepts along the way.

CentOS 8.2.2004 is used as an example, but the method should be readily adaptable to other distros.

## Example pre-requisites
The reader is assumed to have a fresh copy of CentOS 8 available with the following features:-
- The GNOME desktop is installed
- The `epel-release` RPM has been installed
- The `xrdp` and `xrdp-selinux` RPMs are installed from EPEL.

# Theory of operation
## The PAM stack
Currently XRDP is not natively 2FA-aware. However it is possible to implement 2FA in the software layers under XRDP.

The implementation is made in the PAM stack. This is the software stack which sits under most Linux applications, and is responsible for providing authentication services. PAM is extensively described elsewhere, including Wikipedia. If you are not familiar with it, a good place to start is A.P Lawrence's [understanding PAM](https://www.aplawrence.com/Basics/understandingpam.html) page.

## Process overview

- Before using 2FA, the user has gone through a process 
## The google-authenticator RPM

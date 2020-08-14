# Introduction
This page details how to use Authy or Google Authenticator to provide a second factor when logging in to an xrdp system.

## Audience
However it is assumed that the reader is aware of what two-factor (or multi-factor) authentication is, and why it is becoming increasingly important.
An effort has been made to explain other concepts along the way.

CentOS 8.x is used as an example, but the method should be readily adaptable to other distros.

# Theory of operation
Currently XRDP is not natively 2FA-aware. However it is possible to implement 2FA in the software layers under XRDP.

The implementation is made in the PAM stack. This is the software stack which sits under most Linux applications, and is responsible for providing authentication services. PAM is extensively described elsewhere, including Wikipedia. If you are not familiar with it, a good place to start is A.P Lawrence's [understanding PAM](https://www.aplawrence.com/Basics/understandingpam.html) page.

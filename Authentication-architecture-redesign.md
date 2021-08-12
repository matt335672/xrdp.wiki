# Summary
This page summarises some architectural changes that will enable these authentication features:-
- full PAM conversation support
- a solution to https://github.com/neutrinolabs/xrdp/issues/1684

# Drivers and scope
See https://github.com/neutrinolabs/xrdp/discussions/1961

# New terminology
## Session controller
During the exploration of [#1684](https://github.com/neutrinolabs/xrdp/issues/1684), it was determined that all the PAM calls relating to a session need to be made from the same thread of execution. The lifetime of this thread needs to encompass the lifetime of the session, as it is responsible for the lifecycle management of the session.

The nature of the PAM conversation 

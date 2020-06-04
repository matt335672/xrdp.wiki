**Note:** This page describes a feature currently in the development branch of XRDP.

# Description
The Xvnc backend is used to connect xrdp(8) to Xvnc servers which use the RFB protocol.

The RFB protocol as described in [RFC6143](https://tools.ietf.org/html/rfc6143) [March 2011] only supports a single screen and limited resizing of the client when requested by the VNC server.
Later versions of the RFB protocol described in the [RFB community version](https://github.com/rfbproto/rfbproto) allow for these features:-
- server resizes requested by the client.
- multi-monitor support.


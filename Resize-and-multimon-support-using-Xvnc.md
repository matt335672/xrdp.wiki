**Note:** This page describes a feature currently in the development branch of XRDP.

# Description
The Xvnc backend is used to connect xrdp(8) to Xvnc servers which use the RFB protocol.

The RFB protocol as described in [RFC6143](https://tools.ietf.org/html/rfc6143) [March 2011] only supports a single screen and limited resizing of the client when requested by the VNC server.
Later versions of the RFB protocol described in the [RFB community version](https://github.com/rfbproto/rfbproto) allow for these features to be provided by VNC servers which support the `ExtendedDesktopSize` pseudo-encoding:-
- server resizes requested by the client.
- multi-monitor/multi-head support.

From v0.x.y, XRDP contains support for the `ExtendedDesktopSize` pseudo-encoding.

# Supported VNC servers
At the moment, the only known VNC server which supports `ExtendedDesktopSize` is TigerVNC version 1.3.0 and later. This VNC server is packaged with most modern Linux distros.

# Creating a session
XRDP automatically determines the capabilities of a VNC server when it creates a session.

If the RDP client is multi-screen, and the VNC server supports this, the VNC server is asked to configure its screen layout to match that of the RDP client.

In other cases, the VNC server will create a single screen of the dimensions requested by the RDP client.

# Reconnection to a session
XRDP also determines the capabilities of a VNC server when it connects to an existing session.

Suitably equipped VNC servers are asked to reconfigure their screen layouts to match that of the connection client.
zzzzzzzz
The VNC server may not support configuration by the client, or it may be configured to refuse reconnection requests. In this event the RDP client is reconfigured to match the VNC server screen layout.

# Reconnecting to a session
The configuration behaviour above is also followed when reconnecting to an existing session.
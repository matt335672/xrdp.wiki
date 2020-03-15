# Introduction
The _socksdir_ contains file sockets used to link user session components together.

# Contents
The directory is currently a flat directory containing names qualified by the local X display number for the session. At the time of writing, the following sockets can be found in this directory:-

| File   |  Created by? | More info  |
|:--     | :--          | :--      |
| xrdpapi_$DISPLAY                       | chansrv   | [see below](#xrdpapi_display) |
| xrdp_chansrv_$DISPLAY                  | chansrv   | [see below](#xrdp_chansrv_display) |
| xrdp_chansrv_audio_in_socket_$DISPLAY  | chansrv   | [see below](#xrdp_chansrv_audio_)  |
| xrdp_chansrv_audio_out_socket_$DISPLAY | chansrv   | [see below](#xrdp_chansrv_audio_)  |
| xrdp_display_$DISPLAY                  | xorgxrdp module  | [see below](#xrdp_display_display) |
| xrdp_disconnect_display_$DISPLAY       | xorgxrdp module  | [see below](#xrdp_disconnect_display_display) |

An up-to-date list can be found in the source file `common/xrdp_sockets.h`.

## xrdpapi_$DISPLAY
Socket used for communicating with chansrv by libxrdpapi applications (e.g. `vrplayer`)

## xrdp_chansrv_$DISPLAY
This socket is connected to by the XRDP process. It carries virtual channel data between XRDP and chansrv.

## xrdp_chansrv_audio_*
These sockets are connected to by the pulseaudio server in the user's session.
See the [pulseaudio-module-xrdp wiki[(https://github.com/neutrinolabs/pulseaudio-module-xrdp/wiki) for more information on this facility.

## xrdp_display_$DISPLAY
This socket is only present for Xorg-based sessions.
This socket is connected to by the XRDP process. It carries RDP data between XRDP and the X server.

## xrdp_disconnect_display_$DISPLAY
This socket is only present for Xorg-based sessions.
This socket can be used to disconnect a session. It is used by the sesman `dis` tool.
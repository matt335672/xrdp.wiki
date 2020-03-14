# Introduction
The _socksdir_ contains file sockets created by user session components. The XRDP process connects to these file sockets when a session is established, or re-established.

# Contents
The directory is currently a flat directory containing names qualified by the local X display number for the session. At the time of writing, the following sockets can be found in this directory:-

| File   |  Created by? | Purpose  |
|:--     | :--          | :--      |
| xrdpapi_$DISPLAY                       | chansrv   | Socket used for communicating with chansrv by libxrdpapi applications (e.g. `vrplayer`) |
| xrdp_chansrv_$DISPLAY                  | chansrv   | Socket used by the XRDP process to connect to chansrv |
| xrdp_chansrv_audio_in_socket_$DISPLAY  | chansrv   | Used to carry audio from session   |
| xrdp_chansrv_audio_out_socket_$DISPLAY | chansrv   | Used to carry audio to session     |
| xrdp_display_$DISPLAY                  | xorgxrdp module (if used)  | Display channel for X server  |
| xrdp_disconnect_display_$DISPLAY       | xorgxrdp module (if used)  | Used by the sesman `dis` tool to disconnect a session |

An up-to-date list can be found in the source file `common/xrdp_sockets.h`.
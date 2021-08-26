# Summary
This page summarises some architectural changes that will enable these authentication features:-
- full PAM conversation support
- a solution to https://github.com/neutrinolabs/xrdp/issues/1684

## Updates
|Date  | Comment |
|:------|:------- |
|23-Aug-2021 | Extended to cover `xrdp-sesadmin` dataflows |
|24-Aug-2021 | Addressed review comments from @aquesnel and separated out connect and authentication phases |
|26-Aug-2021 | Clerifications and typos identified by @aquesnel are fixed. |

## Diagrams
This page contains some embedded [PlantUML](https://plantuml.com/) diagrams, the source of which is in the dropdown below.
<details>
<summary>Diagram sources</summary>
<pre>
/'============================================================================
  Overview diagram

  This has mostly been put together by @aquesnel
  =========================================================================='/

@startuml overview
participant "Rdp Client" AS client
participant "Xrdp" AS xrdpListner
collections "xrdp per client" AS xrdp 
participant "Session Manager (xrdp-sesman)" AS sesman
collections "Session Driver" AS sdriver
participant "PAM" AS pam
participant "Window Manager" AS wm
participant "X Server" AS x
participant "Channel Server (xrdp-chansrv)" AS chansrv

== Session Initialize ==

activate xrdpListner
activate client
client -> xrdpListner: connect
xrdpListner -> xrdp: fork \n[xrdp_listen_fork(/xrdp/xrdp/xrdp_listen.c)]
activate xrdp 
deactivate xrdpListner

client -> xrdp: send credentials

xrdp -> sesman: connect
activate sesman
sesman -> sdriver: fork and send file descriptor
deactivate sesman
activate sdriver
xrdp -> sdriver: hello (credentials)

activate pam
group PAM conversation
  sdriver -> pam: pam_start()
  sdriver <- pam : pam_conv() callback 1
  xrdp <- sdriver : PAM prompt 1
  client <- xrdp : dialog
  client -> xrdp : user data
  xrdp -> sdriver : PAM response 1
  ... Some messages ...
  sdriver <- pam : pam_conv() callback n
  xrdp <- sdriver : PAM prompt n
  client <- xrdp : dialog n
  client -> xrdp : user data n
  xrdp -> sdriver : PAM response n
  sdriver <- pam : authentication success
end

sesman <- sdriver: Start new session?
activate sesman
sesman -> sdriver: Yes, on display D
deactivate sesman

sdriver -> x: fork
activate x
sdriver -> chansrv: fork
activate chansrv
chansrv -> x: connect
sdriver -> wm: fork
activate wm
wm -> x: connect

sdriver -> xrdp: X display number (D)
sdriver -> sdriver: wait for window manager process to terminate
deactivate sdriver

xrdp -> x: connect \n[lib_mod_connect(/xrdp/xup/xup.c)]
xrdp -> chansrv: connect

== Session In Progress ==

loop until window manager process terminates
  x -> xrdp: display data
  xrdp -> client: display data
  chansrv -> xrdp: channel data
  xrdp -> client: channel data

  client -> xrdp: input data
  xrdp -> x: input data
  client -> xrdp: channel data
  xrdp -> chansrv: channel data
end

== Session End ==

note right of wm
  Some event (eg. user input) causes the Window Manager to terminate
end note

destroy wm
wm -> sdriver: window manager terminated
activate sdriver

sdriver -> x: send SIGTERM
sdriver -> x: wait for X server process to terminate
xrdp <- x : X server closes connection
xrdp -> client: disconnect
destroy x
destroy xrdp
destroy client
sdriver <- x: X server terminated

sdriver -> chansrv: send SIGTERM
sdriver -> chansrv: wait for channel server to terminate
destroy chansrv
sdriver <- chansrv: Channel server terminated

sdriver -> pam: end PAM session
destroy pam

sdriver -> sdriver: clean up sockets
destroy sdriver
sdriver -> sesman: Xrdp-Session terminated
activate sesman
sesman -> sesman: remove session from list of active sessions \n[sig_sesman_session_end(/xrdp/sesman/sig.c)]
deactivate sesman

@enduml

'============================================================================

@startuml connect
participant xrdp
participant sesman
participant sdriver

activate xrdp
activate sesman

xrdp -> sesman : connect

create sdriver
activate sdriver
sesman -> sdriver : xrdp file descriptor (by fork, or message)
xrdp X- sesman : Sesman closes xrdp connection
deactivate sesman

@enduml

'============================================================================

@startuml pam-auth-fail
participant xrdp
participant sesman
participant sdriver
participant "PAM" AS pam

activate xrdp
activate sdriver

xrdp -> sdriver : hello

activate pam
group PAM conversation
  sdriver -> pam: pam_start()
  sdriver <- pam : pam_conv() callback 1
  xrdp <- sdriver : PAM prompt 1
  xrdp -> sdriver : PAM response 1
  ... Some messages ...
  sdriver <- pam : pam_conv() callback n
  xrdp <- sdriver : PAM prompt n
  xrdp -> sdriver : PAM response n
  sdriver <- pam : authentication fail
end
destroy pam
xrdp <- sdriver : Authentication result fail
alt MaxLoginRetryLimit reached (#1739)
  xrdp X- sdriver : sdriver closes xrdp connection
  destroy xrdp
  sesman X- sdriver : sdriver closes sesman connection and exits
  activate sesman
  destroy sdriver
  sesman -> sesman: remove session from list of active sessions

else limit not reached
  note over xrdp
     xrdp can reprompt the user for a new password
  end note
end


@enduml

'============================================================================

@startuml pam-auth-ok
participant xrdp
participant sdriver
participant "PAM" AS pam

activate xrdp
activate sdriver

xrdp -> sdriver : hello

activate pam
group PAM conversation
  sdriver -> pam: pam_start()
  sdriver <- pam : pam_conv() callback 1
  xrdp <- sdriver : PAM prompt 1
  xrdp -> sdriver : PAM response 1
  ... Some messages ...
  sdriver <- pam : pam_conv() callback n
  xrdp <- sdriver : PAM prompt n
  xrdp -> sdriver : PAM response n
  sdriver <- pam : authentication success
end
xrdp <- sdriver : Authentication result success

ref over sdriver, pam : sdriver+PAM are now in a position to \n accept commands from xrdp

@enduml

'============================================================================

@startuml newsession

participant xrdp
participant sesman
participant sdriver
participant "PAM" AS pam
participant "Session Processes" AS wmsession

ref over xrdp, sesman, sdriver, pam : This is preceded by a successful authentication sequence

activate xrdp
activate sdriver
activate sesman
activate pam

xrdp -> sdriver : Connect to session
sesman <- sdriver : Start new session?
sesman -> sdriver : Yes, on display D
sdriver -> pam : pam_open_session()
sdriver -> wmsession : Sdriver forks session processes on display D
activate wmsession
xrdp <- sdriver: Connect to display D
xrdp X- sdriver : sdriver closes xrdp connection
deactivate sdriver
xrdp -> wmsession : xrdp connects to session
... Session runs ...
sdriver <- wmsession : User closes session
activate sdriver
xrdp <- wmsession : X server exits
destroy xrdp
destroy wmsession
sdriver -> pam : pam_close_session() / pam_end()
destroy pam

sesman X- sdriver : sdriver closes sesman connection and exits
destroy sdriver

sesman -> sesman: remove session from list of active sessions

@enduml

'============================================================================

@startuml samesession
participant xrdp
participant sesman
participant sdriver

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

activate xrdp
activate sdriver
activate sesman

xrdp -> sdriver : Connect to session
sesman <- sdriver : Start new session?
sesman -> sdriver : No. Use display D
xrdp <- sdriver: Connect to display D
xrdp X- sdriver : sdriver closes xrdp connection
sesman X- sdriver : sdriver closes sesman connection and exits
destroy sdriver
sesman -> sesman: remove any state data\nrelating to sdriver process

@enduml

'============================================================================

@startuml list-sessions
participant xrdp
participant sesman
participant sdriver

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

activate xrdp
activate sesman
activate sdriver

xrdp -> sdriver : List sessions
sesman <- sdriver : List sessions for user 'X'
loop for each session
sesman -> sdriver : Session data
note right : Contains end-of-list marker
xrdp <- sdriver: Session data
end

@enduml


'============================================================================

@startuml xrdp-done
participant xrdp
participant sesman
participant sdriver
participant "PAM" AS pam

activate xrdp
activate sesman
activate sdriver
activate pam

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

xrdp -X sdriver : xrdp closes sdriver connection
destroy xrdp
sdriver -> pam : pam_close_session() / pam_end() as appropriate
destroy pam
sesman X- sdriver : sdriver closes sesman connection and exits
destroy sdriver
sesman -> sesman: remove any state data\nrelating to sdriver process

@enduml

</pre>
</details>

To regenerate the diagrams, pull this library, run the `generate_auth_images.sh` script, commit the changes and push the library.

# Drivers and scope
See https://github.com/neutrinolabs/xrdp/discussions/1961

# Terminology
## Session
Session is a word which has become somewhat overloaded in computing.

For the purposes of this document, 'session' encompasses the time from a successful login up until the time the user explicitly logs out of the desktop. It's more or less equivalent to a window manager session, a PAM session, or a systemd session.

## Session driver
During the exploration of [#1684](https://github.com/neutrinolabs/xrdp/issues/1684), it was determined that all the PAM calls relating to a PAM session need to be made from the same single thread of execution. The lifetime of this thread needs to encompass the lifetime of the session, as it is responsible for the lifecycle management of the session.

An superficially attractive idea is to incorporate this thread into the sesman process itself. There are many reasons why this isn't a great idea, but there is also at least one show-stopper; On systemd-based systems; when `pam_systemd.so` is called to start a new session, the entire process which makes the call is added to a systemd session. So the lifecycle management thread for a session needs to be in a separate process.

It is proposed to call this process the *session driver* or sdriver for short. It's been difficult to find a clear term for this which won't get confused with "session manager" or "session leader", both of which are used in this name space. Other suggestions are welcome, at least until coding starts!

This process is also a good place to incorporate other logic relating to a single session:-
- Starting the X server, window manager and chansrv processes.
- Stopping the above processes.
- (out-of-scope) User accounting (see [#1408](https://github.com/neutrinolabs/xrdp/issues/1408))
- (out-of-scope) Secret key refreshes for auto-reconnect (see [#1443](https://github.com/neutrinolabs/xrdp/issues/1443))

# Other notes
## Support for other authentication mechanisms
As well as PAM, xrdp supports authentication via *BSD `auth_userokay()`, direct password file access and raw kerberos. These will continue to be supported.
## xrdp-sesrun
The `xrdp-sesrun` utility will require updating to use these dataflows. In the diagrams below, simply substitute `xrdp-sesman` for `xrdp`. Additionally, code will need to be added to `xrdp-sesman` to interact with the user at the terminal.

This utility can then be used as a diagnostic for the dataflows below.

## xrdp-sesadmin
This utility is pretty useless in its present form, but has potential and in the opinion of the author should be retained and expanded in the future.

It will also require updating in a similar way to `xrdp-sesrun` to support the flows below. There will be common code between the two utilities which can be shared.

# Process Responsibilities
## xrdp-sesman
There is a single instance of this process running on a system.
It is responsible for:-
- Providing a single point-of-contact for xrdp and the xrdp-sesrun and xrdp-sesadmin utilities.
- Acting as a directory for existing xrdp sessions.
- Allocating X servers for new xrdp sessions.

## xrdp-sdriver
There is an instance of this process running for each xrdp session on a system.
It is responsible for:-
- Starting and stopping session executables (X server, window manager and chansrv)
- All interactions with the PAM stack
- All session lifecycle management operations.

## xrdp
There is a single master instance of this process running on a system, plus a separate forked process for each active xrdp connection.

It is responsible for:-
- User interation during the authentication phase
- Managing connections
- Fowarding/converting data between the RDP client, the backend X server and chansrv.


# Data flows
The following diagrams show the interactions between xrdp, sesman,the session driver (sdriver) and the PAM stack

Interactions will generally follow the following three stages:-

1) A connection phase, where xrdp connects to sesman/sdriver
2) An authentication phase where authentications are attempted and re-attempted
3) A command phase, where a command is executed for the authenticated user.

## Connection phase
[[images/connect.png]]

## Authentication phase
### Failed Authentication
[[images/pam-auth-fail.png]]

### Successful Authentication
[[images/pam-auth-ok.png]]

## Command phase
### Connect session (new session started)
[[images/newsession.png]]

Note that after 'connent session' completes, the connection to `sdriver` is closed and no further commands can be sent.
### Connection session (existing session reconnected)
[[images/samesession.png]]

Note that after 'connent session' completes, the connection to `sdriver` is closed and no further commands can be sent.
### Connection session (existing session reconnected)

### List existing sessions
This dataflow is currently exclusive to the `xrdp-sesadmin` utility. In the diagram, read `xrdp-sesadmin` for `xrdp`.

It should be now clear how other commands apart from 'list sessions' can be dropped in to this model.

This also illustrates that SCP messages:-
- Should be relatively small (i.e. we don't send an array with megabytes of data)
- Should not be queued. If an SCP message cannot be sent in a timely fashion an error should be generated.

[[images/list-sessions.png]]

## Other dataflows
### xrdp done
This dataflow is also by `xrdp` (or `xrdp-sesadmin`) to close the link to `sdriver`, provided a 'connect session' command has not been sent.

[[images/xrdp-done.png]]

# Overview
This diagram shows a complete overview of an xrdp session, including the RDP client. The session has these characteristics:-
- Authentication happens on first go
- A new session is started
- the client remains connected for the whole of the session.
[[images/overview.png]]


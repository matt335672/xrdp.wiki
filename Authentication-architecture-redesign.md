# Summary
This page summarises some architectural changes that will enable these authentication features:-
- full PAM conversation support
- a solution to https://github.com/neutrinolabs/xrdp/issues/1684

## Updates
|Date  | Comment |
|:------|:------- |
|23-Aug-2021 | Extended to cover `xrdp-sesadmin` dataflows |

## Diagrams
This page contains some embedded [PlantUML](https://plantuml.com/) diagrams, the source of which is in the dropdown below.
<details>
<summary>Diagram sources</summary>
<pre>
@startuml pam-auth-ok
participant xrdp
participant sesman
participant sdriver

xrdp -> sesman : hello

create sdriver
activate sdriver
sesman -> sdriver : hello
note right
    sdriver forked by sesman.
    This message may not be
    needed because of the fork
end note
xrdp X- sesman : Sesman closes xrdp connection
group PAM conversation
xrdp <- sdriver : PAM prompt 1
xrdp -> sdriver : PAM response 1
... Some messages ...
xrdp <- sdriver : PAM prompt n
xrdp -> sdriver : PAM response n
end
xrdp <- sdriver : Authentication result success

@enduml

'============================================================================

@startuml pam-auth-fail
participant xrdp
participant sesman
participant sdriver

xrdp -> sesman : hello

create sdriver
activate sdriver
sesman -> sdriver : hello
xrdp X- sesman : Sesman closes xrdp connection
group PAM conversation
xrdp <- sdriver : PAM prompt 1
xrdp -> sdriver : PAM response 1
... Some messages ...
xrdp <- sdriver : PAM prompt n
xrdp -> sdriver : PAM response n
end
xrdp <- sdriver : Authentication result fail
destroy sdriver
note over sesman
    sesman gets a read of zero bytes on the sdriver
    connection and deallocates resources.
end note

@enduml

'============================================================================

@startuml newsession

participant xrdp
participant sesman
participant sdriver

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

xrdp -> sdriver : Start session
sesman <- sdriver : Start new session?
sesman -> sdriver : Yes, on display D
note over sdriver
   sdriver calls pam_open_session()
   sdriver forks session on display D
end note
xrdp <- sdriver: Connect to display D
xrdp X- sdriver : sdriver closes xrdp connection
... Session runs ...
note over sdriver
   sdriver calls pam_close_session() / pam_end()
end note
sesman X- sdriver : sdriver closes sesman connection and exits
destroy sdriver
note over sesman
    sesman gets a read of zero bytes on the sdriver
    connection and deallocates resources.
end note

@enduml

'============================================================================

@startuml samesession
participant xrdp
participant sesman
participant sdriver

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

xrdp -> sdriver : Start session
sesman <- sdriver : Start new session?
sesman -> sdriver : No. Use display D
xrdp <- sdriver: Connect to display D
xrdp X- sdriver : sdriver closes xrdp connection
sesman X- sdriver : sdriver closes sesman connection and exits
destroy sdriver
note over sesman
    sesman gets a read of zero bytes on the sdriver
    connection and deallocates resources.
end note

@enduml

'============================================================================

@startuml list-sessions
participant xrdp
participant sesman
participant sdriver

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

xrdp -> sdriver : List sessions
sesman <- sdriver : List sessions for user 'X'
loop for each session
sesman -> sdriver : Session data
note right : Contains end-of-list marker
xrdp <- sdriver: Session data
end

note over xrdp : The connection at this point is left open

@enduml


'============================================================================

@startuml xrdp-done
participant xrdp
participant sesman
participant sdriver

ref over xrdp, sesman, sdriver : This is preceded by a successful authentication sequence

xrdp -X sdriver : xrdp closes sdriver connection
sesman X- sdriver : sdriver closes sesman connection and exits
destroy sdriver
note over sesman
    sesman gets a read of zero bytes on the sdriver
    connection and deallocates resources.
end note

@enduml

</pre>
</details>

To regenerate the diagrams, pull this library, run the `generate_auth_images.sh` script, commit the changes and push the library.

# Drivers and scope
See https://github.com/neutrinolabs/xrdp/discussions/1961

# New terminology
## Session driver
During the exploration of [#1684](https://github.com/neutrinolabs/xrdp/issues/1684), it was determined that all the PAM calls relating to a session need to be made from the same single thread of execution. The lifetime of this thread needs to encompass the lifetime of the session, as it is responsible for the lifecycle management of the session.

An superficially attractive idea is to incorporate this thread into the sesman process itself. There are many reasons why this isn't a great idea, but there is also at least one show-stopper; On systemd-based systems; when `pam_systemd.so` is called to start a new session, the entire process which makes the call is added to a systemd session. So the lifecycle management thread for a session needs to be in a separate process.

It is proposed to call this process the *session driver* or sdriver for short. It's been difficult to find a clear term for this which won't get confused with "session manager" or "session leader", both of which are used in this name space. Other suggestions are welcome, at least until coding starts!

# Other notes
## Support for other authentication mechanisms
As well as PAM, xrdp supports authentication via *BSD `auth_userokay()`, direct password file access and raw kerberos. These will continue to be supported.
## xrdp-sesrun
The `xrdp-sesrun` utility will require updating to use these dataflows. In the diagrams below, simply substitute `xrdp-sesman` for `xrdp`. Additionally, code will need to be added to `xrdp-sesman` to interact with the user at the terminal.

This utility can then be used as a diagnostic for the dataflows below.

## xrdp-sesadmin
This utility is pretty useless in its present form, but has potential and in the opinion of the author should be retained and expanded in the future.

It will also require updating in a similar way to `xrdp-sesrun` to support the flows below. There will be common code between the two utilities which can be shared.

# Data flows
The following diagrams show the interactions between xrdp, sesman and the session driver sdriver

## Successful Authentication
[[images/pam-auth-ok.png]]

## Failed Authentication
[[images/pam-auth-fail.png]]

## New session
[[images/newsession.png]]

## Resume existing session
[[images/samesession.png]]

## List existing sessions
This dataflow is exclusive to the `pam-sesadmin` utility. In the diagram, read `pam-sesadmin` for `xrdp`.

It should be clear how other commands apart from 'list sessions' can be dropped in to this model.

This also illustrates that SCP messages:-
- Should be relatively small (i.e. we don't send an array with megabytes of data)
- Should not be queued. If an SCP message cannot be sent in a timely fashion an error should be generated.

[[images/list-sessions.png]]

## xrdp done
This dataflow is also used by the `pam-sesadmin` utility, but may also be encountered if xrdp exits unexpectedly.

[[images/xrdp-done.png]]

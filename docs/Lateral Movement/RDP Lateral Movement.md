# RDP Lateral Movement

- [Overview](#RDPLateralMovement-Overview)
- [Lateral Movement (Interactive)](#RDPLateralMovement-LateralMovement(Interactive))
- [Lateral Movement (Non-interactive)](#RDPLateralMovement-LateralMovement(Non-interactive))
- [RDP Session Hijacking](#RDPLateralMovement-RDPSessionHijacking)
  - [Enumeration](#RDPLateralMovement-Enumeration)
  - [Hijack with service](#RDPLateralMovement-Hijackwithservice)
  - [Hijack with Mimikatz](#RDPLateralMovement-HijackwithMimikatz)

# Overview

Remote Desktop Protocol (RDP) is an administrative interface on Windows systems that can be to remotely access systems through a graphical console. RDP is useful as a [lateral movement](/display/STA/Lateral+Movement) technique for remote desktop

# Lateral Movement (Interactive)

You can simply use use the RDP client (mstsc.exe) or other third party clients like you normally would. Remember you can also potentially proxy these over an [implant](/display/STA/Implants) if you don't have graphical access to a desktop session in the target environment.

# Lateral Movement (Non-interactive)

Tools like [SharpRDP](https://github.com/0xthirteen/SharpRDP) will let you use RDP in a non-interactive way to execute code remotely. This is useful to perform lateral movement via RDP when it is not possible or desirable to this via a graphical client.

# RDP Session Hijacking

In the event that local administrator access has been obtained on a target system an attacker it is possible to hijack the RDP session of another user. This eliminates the need for the attacker to discover credentials of that user. This technique was initially discovered by Alexander Korznikov and it has been described in his blog.

### Enumeration

The list of available sessions that can be used can be retrieved from the Windows Task Manager in the tab “Users“.

![](https://pentestlab.files.wordpress.com/2018/04/rpd-sessions-gui.png?w=760)

The same information can be obtained from the command prompt

query user

![RDP Sessions Terminal](https://pentestlab.files.wordpress.com/2018/04/rdp-sessions-terminal.png?w=760)

### Hijack with service

Creating a service that will execute **tscon** with system level privileges will hijack the session that has 3 as ID.

1. `sc create sesshijack binpath=` `"cmd.exe /k tscon 3 /dest:rdp-tcp#0"`
2. `net start sesshijack`

![RDP Session Hijacking via Service](https://pentestlab.files.wordpress.com/2018/04/rdp-session-hijacking-via-service.png?w=760)

When the service start the user  “**test**” can use the session of netbiosX without knowing his password.

![RDP Session Hijacking via Service - netbiosX User](https://pentestlab.files.wordpress.com/2018/04/rdp-session-hijacking-via-service-netbiosx-user.png?w=760)

### Hijack with Mimikatz

Mimikatz also supports this technique. The first step is to retrieve the list of Terminal Services sessions.

1. `ts::sessions`

![Mimikatz - Terminal Services Sessions](https://pentestlab.files.wordpress.com/2018/04/mimikatz-terminal-services-sessions1.png?w=760)

Attempts to use the session 1 directly will fail since Mimikatz has not been executed as SYSTEM. Therefore the following commands will elevate the token from Local Administrator to SYSTEM in order to use another session without the need to know the password of the user.

1. `ts::remote /id:1`
2. `privilege::debug`
3. `token::elevate`

![](https://pentestlab.files.wordpress.com/2018/04/mimikatz-rdp-session-hijacking.png?w=760)

Executing again the following command will hijack the session of the netbiosX user.

1. `ts::remote /id:1`

![](https://pentestlab.files.wordpress.com/2018/04/mimikatz-rdp-session-of-netbiosx.png?w=760)
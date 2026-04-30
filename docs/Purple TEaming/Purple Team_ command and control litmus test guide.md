# Purple Team: command and control litmus test guide

# Table of Contents

- [Overview](#PurpleTeam:commandandcontrollitmustestguide-Overview)
- [The Litmus Test](#PurpleTeam:commandandcontrollitmustestguide-TheLitmusTest)
- [Command & Control Frameworks](#PurpleTeam:commandandcontrollitmustestguide-Command&ControlFrameworks)
  - [Mythic (#1 choice)](#PurpleTeam:commandandcontrollitmustestguide-Mythic(#1choice))

# Overview

This article formalises and standardises the playbook we use to assess a [Command and Control (C2)](/pages/viewpage.action?pageId=42435136) framework in regards to whether it meets our minimum requirements for [Purple Team](/display/STA/Purple+Team) operations.

# The Litmus Test

Without going onside the framework, how "easy" it to:

1. generate a http-based executable (.exe) agent beacon,
2. deliver the executable agent beacon on target,
3. generate a SMB-based DLL agent beacon,
4. deliver the SMB agent beacon on target
5. link to the 2 beacons together

# Command & Control Frameworks

## Mythic (#1 choice)

Scorecard

| HTTP Beacon (EXE) | Beacon #1 Delivery | SMB Beacon (DLL) | Beacon #2 Delivery | B2B |
| --- | --- | --- | --- | --- |
| 5/5 | 3/5 | 4/5 | 4/5 | 5/5 |

- -1 point because need an external webserver to host beacon files  
  **[Cobalt Strike](/display/STA/Cobalt+Strike)** has the capability to run an internal web server for web delivery
- -1 point because it does not have the internal capability to run "basic" phishing attacks  
  **[Cobalt Strike](/display/STA/Cobalt+Strike)** can internally generate basic HTA files
- -1 point because while the apollo agent does have a "jump" subcommand to connect to target host via a protocol (i.e. psexec, wmi); it only supports delivery of executeable (.exe) agent beacons.   
  **[Cobalt Strike](/display/STA/Cobalt+Strike)**'s jump subcommand supports transferring any format of agent beacon to the target via the selected jump method (i.e. jump\_psexec, jump\_winrm).
- -1 point because it is not easily possible to set a custom DLL export  
  To be fair, scarecrow\_wrapper does have this functionality (afaik) but it is limited to commandline calling; since we are using scarecrow\_wrapper within a docker container through a web interface, the functionality is not avaiable.
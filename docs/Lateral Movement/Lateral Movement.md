# Lateral Movement

- [Overview](#LateralMovement-Overview)
- [Operational Security Guidance](#LateralMovement-OperationalSecurityGuidance)
  - [Remote Host Reconnaissance Tools](#LateralMovement-RemoteHostReconnaissanceTools)
- [Lateral Movement Techniques](#LateralMovement-LateralMovementTechniques)
  - [Code Execution Techniques Useful For Lateral Movement](#LateralMovement-CodeExecutionTechniquesUsefulForLateralMovement)

# Overview

Lateral movement is the process of moving from one system to another during an Adversary Simulation Exercise. Lateral movement typically involves remotely executing code on system to stage an [implant](/display/STA/Implants).

# Operational Security Guidance

Prior to laterally moving to a host you should check the host for any defensive controls that you need to be aware or or evade first. This is to ensure that the lateral movement method, the code execution method and the executed payload will work as expected and won't be detected.

The following should be checked on the remote host:

- Anti-virus
- [EDR](/pages/viewpage.action?pageId=43614308)
- Logging forwarding configuration like Windows Event Forwarding (WEF) or logging agents like the Splunk Universal Forwarder
- Application whitelisting

## Remote Host Reconnaissance Tools

- [Scout](https://github.com/jaredhaight/scout) (.NET)
- [Seatbelt](https://github.com/GhostPack/Seatbelt) (.NET)

# Lateral Movement Techniques

- [WMI](/pages/viewpage.action?pageId=43614332)
- [DCOM](/display/STA/DCOM)
- [Group Policy](/display/STA/Group+Policy)
- [RDP](/display/STA/RDP+Lateral+Movement)
- [Service Control Manager (SCM)](/pages/viewpage.action?pageId=43614324)
- [Scheduled Tasks](/display/STA/Windows+Scheduled+Tasks)

Desired lateral movement guidance (TODO):

- PSExec
- PSRemoting

## Code Execution Techniques Useful For Lateral Movement

- [DLL Hijacking](/display/STA/DLL+Hijacking)
- [.NET REPL](/display/STA/.NET+REPL+Interfaces%3A+Interactive+Consoles+For+.NET+Languages)
- [MSBuild](/display/STA/MSBuild)
- [Workflow Compiler](/display/STA/Microsoft+Workflow+Compiler)
# DLL Hijacking

- [Overview](#DLLHijacking-Overview)
  - [MITRE ATT&CK Mapping](#DLLHijacking-MITREATT&CKMapping)
- [Lateral Movement](#DLLHijacking-LateralMovement)
  - [Moving Executables To A Different Folder](#DLLHijacking-MovingExecutablesToADifferentFolder)
  - [Services With Missing DLLs](#DLLHijacking-ServicesWithMissingDLLs)
- [Hijackable DLLs](#DLLHijacking-HijackableDLLs)
- [Tools](#DLLHijacking-Tools)
  - [Public Tools](#DLLHijacking-PublicTools)
  - [Internal Tools](#DLLHijacking-InternalTools)

# Overview

DLL hijacking refers to a variety of techniques that can used to load an arbitrary DLL into an executable. Typically this involves planting a malicious DLL file in a location in the DLL search order path for an executable. DLL hijacking is useful as a technique to execute arbitrary code and evade prevention and detection controls (e.g. application whitelisting). For these reasons, DLL hijacking is useful on a Adversary Simulation Exercises for code execution, persistence, and lateral movement.

Broadly there are several distinct categories of DLL hijacking as documented by [Wietze Beukema - Hijacking DLLs in Windows](https://www.wietzebeukema.nl/blog/hijacking-dlls-in-windows):

**DLL Replacement**

"Replace a legitimate DLL with an evil DLL. This can be combined with DLL Proxying, which ensures all functionality of the original DLL remains intact."

**DLL Search Order Hijacking**

"DLLs specified by an application without a path are searched for in fixed locations in a specific order. Hijacking the search order takes place by putting the evil DLL in a location that is searched in before the actual DLL. This sometimes includes the working directory of the target application."

**Phantom DLL Hijacking**

"Drop an evil DLL in place of a missing/non-existing DLL that a legitimate application tries to load."

**DLL Redirection**

"Change the location in which the DLL is searched for, e.g. by editing the %PATH% environment variable, or .exe.manifest / .exe.local files to include the folder containing the evil DLL."

**WinSxS DLL Replacement (DLL Side Loading)**

"Replace the legitimate DLL with the evil DLL in the relevant WinSxS folder of the targeted DLL. Often referred to as DLL side-loading."

**Relative Path DLL Hijacking**

"Copy (and optionally rename) the legitimate application to a user-writeable folder, alongside the evil DLL. In the way this is used, it has similarities with (Signed) Binary Proxy Execution. A variation of this is (somewhat oxymoronically called) ‘bring your own LOLbin’ in which the legitimate application is brought with the evil DLL (rather than copied from the legitimate location on the victim’s machine)."

## MITRE ATT&CK Mapping

- [MITRE - ATT&CK - T1574: Hijack Execution Flow](https://attack.mitre.org/techniques/T1574/)
- [MITRE - ATT&CK - T1574.001: Hijack Execution Flow: DLL Search Order Hijacking](https://attack.mitre.org/techniques/T1574/001/)
- [MITRE - ATT&CK - T1574.002: Hijack Execution Flow: DLL Side-Loading](https://attack.mitre.org/techniques/T1574/002/)

# Lateral Movement

## Moving Executables To A Different Folder

Lateral movement can be performed via DLL hijacking by first copying a hijackable executable and a DLL payload to a working directory, then remotely executing the hijackable executable. For example:

1. Copy C:\Windows\System32\Dism.exe to C:\Users\Public\Dism.exe on the remote system.
2. Upload your DLL payload to C:\Users\Public\DismCore.dll on the remote system.
3. Remotely invoke C:\Users\Public\Dism.exe via techniques such as [WMI](/pages/viewpage.action?pageId=43614332):

```
wmic /node:"workstation001.target.co.nz" process call create "C:\Users\Public\Dism.exe"
```

## Services With Missing DLLs

See [Service Control Manager (SCM)](/pages/viewpage.action?pageId=43614324) and [DLL Hijacks - Windows Services](/display/STA/DLL+Hijacks+-+Windows+Services).

# Hijackable DLLs

This section is intended to document tested and reliable DLL hijack issues in commonly found and highly trusted executables. This is not intended to be an exhaustive list, but rather a high quality list of "things that just work".

- [Windows Executables](/display/STA/DLL+Hijacks+-+Windows+Executables)
- [Windows Services](/display/STA/DLL+Hijacks+-+Windows+Services)
- [Non-Windows Microsoft Executables](/display/STA/DLL+Hijacks+-+Non-Windows+Microsoft+Executables)
- [Google Executables](/display/STA/DLL+Hijacks+-+Google+Executables)

# Tools

## Public Tools

- [FireEye - DueDLLigence](https://github.com/fireeye/DueDLLigence) (.NET)
- [SharpDllProxy](https://github.com/Flangvik/SharpDllProxy) (Native DLL / .NET Tooling)
- [Matterpreter - HijackHunter](https://github.com/matterpreter/OffensiveCSharp/tree/master/HijackHunter) (.NET)

## Internal Tools

- TANGLED VULTURE (.NET)
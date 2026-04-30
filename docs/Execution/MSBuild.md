# MSBuild

- [Overview](#MSBuild-Overview)
- [Known Detection](#MSBuild-KnownDetection)
- [Usage](#MSBuild-Usage)
  - [Basic Invocation](#MSBuild-BasicInvocation)
  - [Suppressing Console Output](#MSBuild-SuppressingConsoleOutput)
  - [Avoiding Command Line Arguments](#MSBuild-AvoidingCommandLineArguments)
  - [Lateral Movement](#MSBuild-LateralMovement)
  - [Check MSBuild Version](#MSBuild-CheckMSBuildVersion)
  - [Create & Copy Payload](#MSBuild-Create&CopyPayload)
  - [Invoke MSBuild Remotely](#MSBuild-InvokeMSBuildRemotely)
    - [WMI Via Command Line (wmic.exe)](#MSBuild-WMIViaCommandLine(wmic.exe))
    - [WMI Via PowerShell](#MSBuild-WMIViaPowerShell)
    - [WMI Via .NET Assembly (SharpWMI)](#MSBuild-WMIVia.NETAssembly(SharpWMI))
    - [SMB Via Sysinternals PsExec](#MSBuild-SMBViaSysinternalsPsExec)
- [Tips & Tricks](#MSBuild-Tips&Tricks)
- [Tools](#MSBuild-Tools)
  - [Public Tools](#MSBuild-PublicTools)
  - [Internal Tools](#MSBuild-InternalTools)

# Overview

The Microsoft Build Engine (MSBuild) is a tool present on modern versions of Windows used to build and compile applications written in managed .NET languages or C++. MSBuild takes an XML project file as input that describes the application to be built which can contain in-line tasks written in managed .NET languages (i.e. arbitrary C# code in the XML file used as input). This can be abused by an adversary to create a malicious XML project file that executes arbitrary code when MSBuild runs. The primary use cases for this technique are to either perform initial shellcode staging on a system or [lateral movement](/display/STA/Lateral+Movement) to another system. The use of MSBuild may also be useful to circumvent poorly configured application whitelisting solutions that blindly trust Microsoft binaries.

Microsoft Documentation:

- [Visual Studio 2019 - MSBuild](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild?view=vs-2019)
- [Visual Studio 2019 - MSBuild Inline Tasks](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-inline-tasks?view=vs-2019)

# Known Detection

Generic usage of the MSBuild technique is known to be detected the following anti-virus and [EDR](/pages/viewpage.action?pageId=43614308) software:

- Microsoft Defender for Identity
- Bitdefender

# Usage

## Basic Invocation

1. Create a malicious XML project file that executes your desired code (e.g. a [PowerLessShell](https://github.com/Mr-Un1k0d3r/PowerLessShell) payload that stages shellcode).
2. Run `msbuild.exe payload.xml` to execute the payload.

## Suppressing Console Output

The `/NoConsoleLogger` or `/NoConLog` flags can be used to suppress console output from MSBuild. A visible command window is still spawned while using these flags, but most output text is suppressed. This may be useful in cases where displaying the command window running MSBuild is unavoidable.

## Avoiding Command Line Arguments

Running `msbuild.exe` without any arguments will cause MSBuild to search for `*.csproj` or `*.proj` files in the directory. If a file with one of these extensions is found, then it will be executed as a project file by MSBuild. This may be useful in cases where detection of MSBuild is dependent on command line arguments being present.

## Lateral Movement

MSBuild can be used to laterally move to a system by first copying a XML project file to a remote system and then remotely invoking MSBuild.

## Check MSBuild Version

Before laterally moving to a system you need to check what version of MSBuild (`msbuild.exe`) is present on the remote system and create an appropriate payload. This is necessary so that you know where `msbuild.exe` is located in order to invoke it and also so you create a payload that will successfully execute on the target architecture (i.e. to avoid running a x64 payload on an x86 system).

First you should check what versions of the .NET Framework are installed:

- x86: `C:\Windows\Microsoft.NET\Framework\`
- x64: `C:\Windows\Microsoft.NET\Framework64\`

You can then check for the presence of *msbuild.exe* under the directory for the specific version of the .NET Framework you wish to target. Common locations include:

- x64 & .NET v4: `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe`
- x64 & .NET v3.5: `C:\Windows\Microsoft.NET\Framework64\v3.5\MSBuild.exe`
- x86 & .NET v4: `C:\Windows\Microsoft.NET\Framework\v4.0.30319\MSBuild.exe`
- x86 & .NET v3.5: `C:\Windows\Microsoft.NET\Framework\v3.5\MSBuild.exe`

## Create & Copy Payload

Create a XML project file payload suitable for the target architecture and copy it to the remote system. Typically this is performed using SMB to copy the file to location readable and writable by all users such as `C:\Users\Public\`. Alternatively you could host the project file in a network location such as a Windows file share readable by all users.

## Invoke MSBuild Remotely

You now need to invoke `msbuild.exe` remotely and point it to the location of the project file. This can be achieved through any means that allows you to execute a process and specify arguments but is most commonly achieved using [WMI](/pages/viewpage.action?pageId=43614332). Some example ways to remotely invoke are `msbuild.exe` shown below:

### WMI Via Command Line (wmic.exe)

```
wmic /node:"workstation001.target.co.nz" process call create "cmd /c C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe c:\Users\Public\payload.xml /noconsolelogger && del C:\Users\Public\payload.xml"
```

Note that this particular method will auto delete the XML file once `msbuild.exe` terminates. Also note the usage of `/noconsolelogger`  to avoid logging the MSBuild output to the console.

### WMI Via PowerShell

```
Invoke-WmiMethod -ComputerName workstation001.target.co.nz -Class Win32_Process -Name Create -ArgumentList “C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe c:\Users\Public\payload.xml”
```

### WMI Via .NET Assembly (SharpWMI)

```
SharpWMI.exe action=create computername=workstation001.target.co.nz command=“C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe c:\Users\Public\payload.xml”
```

### SMB Via Sysinternals PsExec

```
PsExec64.exe -accepteula \\workstation001.target.co.nz "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\MSBuild.exe" "c:\Users\Public\payload.xml"
```

# Tips & Tricks

- Make sure you clean up the project files on the remote systems once you no longer need them (note that they aren't able to be deleted if `msbuild.exe` is still running).
- The filename and extension of the XML project file can by anything you want.
- Sometimes long running MSBuild processes automatically terminate for unknown reasons. If you are injecting code into `msbuild.exe` itself then consider migrating to another process once you are on the remote system.
- You can evade detection looking for process creation of `msbuild.exe` by creating a copy of `msbuild.exe` to a different location and name before invoking it.

# Tools

## Public Tools

- [PowerLessShell](https://github.com/Mr-Un1k0d3r/PowerLessShell)
- [TikiSpawn](https://github.com/rasta-mouse/TikiTorch/blob/master/Aggressor/Templates/TikiSpawn.xml)
- [FortyNorth Security - Aggressive MSBuild](https://www.fortynorthsecurity.com/aggressive-msbuild-bypass-detection/)
- [rvrsh3ll - MSBuildAPICaller](https://github.com/rvrsh3ll/MSBuildAPICaller)

## Internal Tools

- CYNICAL OSPREY can create MSBuild payloads which execute shellcode.
- JOVIAL FINCH can create MSBuild payloads which execute shellcode.
- DAZED FALCON can create MSBuild payloads which execute shellcode.
- [SHROUDED EMU](https://bitbucket.cybercx.com.au/projects/STATOOLS/repos/cosmic-aviary/browse/SHROUDEDEMU) can create MSBuild payloads which execute embedded .NET assemblies.
- PENGUIN SLIDE can be used to automate lateral movement using MSBuild payloads.
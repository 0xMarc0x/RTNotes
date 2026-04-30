# .NET REPL Interfaces: Interactive Consoles For .NET Languages

- [Overview](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-Overview)
- [C# REPL Command Line Interface (csi.exe / rcsi.exe)](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-C#REPLCommandLineInterface(csi.exe/rcsi.exe))
  - [Common Locations](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-CommonLocations)
  - [No Visual Studio?](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-NoVisualStudio?)
  - [Script Execution Methods](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-ScriptExecutionMethods)
  - [Lateral Movement](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-LateralMovement)
  - [Tools](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-Tools)
    - [Internal Tools](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-InternalTools)
- [F# REPL Command Line Interface (fsi.exe)](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-F#REPLCommandLineInterface(fsi.exe))
- [References](#id-.NETREPLInterfaces:InteractiveConsolesFor.NETLanguages-References)

# Overview

The .NET framework and associated support tools installed with Visual Studio include several read-evaluate-print-loop (REPL) tools. These tools essentially provide you with an interactive scripting-like environment to interact with .NET languages similar to what you may be familiar with in other languages (e.g. interactive Python shells). These REPL tools can be used to perform initial shellcode staging on a system or [lateral movement](/display/STA/Lateral+Movement) to another system. In some cases the use of REPL tools may be useful to circumvent poorly configured application whitelisting solutions that blindly trust Microsoft binaries.

# C# REPL Command Line Interface (csi.exe / rcsi.exe)

A REPL interface for C# named *csi.exe* is shipped with both Visual Studio and Roslyn. The *csi.exe* executable be used to used to execute arbitrary C# code on systems. The *csi.exe* executable is digitally signed by Microsoft.

A pre-release version of this REPL tool named *rcsi.exe* was included with Microsoft Roslyn CTP v1 but now seems impossible to find (please update this is page if you can find a copy).

## Common Locations

*csi.exe* can typically be found in the following locations on Windows systems:

Visual Studio 2019:

```
C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\MSBuild\Current\Bin\Roslyn\
```

Visual Studio 2017:

```
c:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin\Roslyn\csi.exe
```

Visual Studio 2015:

```
C:\Program Files (x86)\MSBuild\14.0\bin\csi.exe
```

## No Visual Studio?

If Visual Studio isn't installed you can copy *csi.exe* and it's required dependencies to the target system from:

- A system where Visual Studio **is** installed.
- The [Microsoft.Net.Compilers](https://www.nuget.org/packages/Microsoft.Net.Compilers) NuGet package

The following appears to the minimum set of files that need to be copied:

```
csi.exe
csi.exe.config
csi.rsp
Microsoft.Build.Tasks.CodeAnalysis.dll
Microsoft.CodeAnalysis.CSharp.dll
Microsoft.CodeAnalysis.CSharp.Scripting.dll
Microsoft.CodeAnalysis.dll
Microsoft.CodeAnalysis.Scripting.dll
Microsoft.CodeAnalysis.VisualBasic.dll
System.Buffers.dll
System.Collections.Immutable.dll
System.Memory.dll
System.Numerics.Vectors.dll
System.Reflection.Metadata.dll
System.Runtime.CompilerServices.Unsafe.dll
```

## Script Execution Methods

There are three main ways you can execute C# code with *csi.exe*:

```
csi.exe
<interactive console loads>
Console.WriteLine("blah");
```

```
csi.exe
<interactive console loads>
#load C:\Users\Public\payload.csx
```

```
csi.exe "C:\Users\Public\payload.csx"
```

## Lateral Movement

Lateral movement with *csi.exe* is similar to [MSBuild](/display/STA/MSBuild) except you are running *csi.exe* instead. You need to create a C# script payload and copy it to the remote system before executing it with *csi.exe*.

You will also need to copy *csi.exe* and dependencies to the remote system if most cases unless Visual Studio is installed. A copy of the required files is available on [here](https://git.roach.nz/inslain/CSharpREPL).

## Tools

### Internal Tools

- CYNICAL OSPREY can create C# payloads compatible with *csi.exe* which execute shellcode.

# F# REPL Command Line Interface (fsi.exe)

A REPL interface for F# named *fsi.exe* is shipped with both Visual Studio and Roslyn. The *fsi.exe* executable be used to used to execute arbitrary F# code on systems. The *fsi.exe* executable is digitally signed by Microsoft.

TODO: Documentation and tools for abusing *fsi.exe*

# References

- [api0cradle - Ultimate AppLocker ByPass List - Csi.exe](https://github.com/api0cradle/UltimateAppLockerByPassList/blob/master/md/Csi.exe.md)
- [Living Off The Land Binaries and Scripts (and also Libraries) - csi.exe](https://lolbas-project.github.io/lolbas/OtherMSBinaries/Csi/)
- [Living Off The Land Binaries and Scripts (and also Libraries) - rcsi.exe](https://lolbas-project.github.io/lolbas/OtherMSBinaries/Rcsi/)
- [Matt Nelson - Bypassing Application Whitelisting By Using rcsi.exe](https://enigma0x3.net/2016/11/21/bypassing-application-whitelisting-by-using-rcsi-exe/)
- [Microsoft - Windows Defender Application Control design guide - Microsoft recommended block rules](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/microsoft-recommended-block-rules)
- [Microsoft - MSDN Magazine: Essential .NET - C# Scripting](https://docs.microsoft.com/en-us/archive/msdn-magazine/2016/january/essential-net-csharp-scripting)
- [Red Canary - Detecting attacks leveraging the .NET Framework](https://redcanary.com/blog/detecting-attacks-leveraging-the-net-framework/)
- [Forty North Security - What the F#\*%](https://fortynorthsecurity.com/blog/what-the-f/)
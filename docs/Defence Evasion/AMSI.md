# AMSI

- [Overview](#AMSI-Overview)
- [Anti-Virus Support For AMSI](#AMSI-Anti-VirusSupportForAMSI)
- [Bypass Techniques](#AMSI-BypassTechniques)
  - [In Memory Patching](#AMSI-InMemoryPatching)
  - [PowerShell Reflection Method](#AMSI-PowerShellReflectionMethod)
  - [PowerShell Version 2](#AMSI-PowerShellVersion2)
- [Unregistering AMSI Providers](#AMSI-UnregisteringAMSIProviders)
- [Attach A Debugger](#AMSI-AttachADebugger)
- [Renaming executable to amsi.dll](#AMSI-Renamingexecutabletoamsi.dll)
  - [Renaming wscript.exe/cscript.exe to amsi.dll](#AMSI-Renamingwscript.exe/cscript.exetoamsi.dll)
  - [PowerShell](#AMSI-PowerShell)
  - [.NET Assemblies](#AMSI-.NETAssemblies)
- [Cobalt Strike](#AMSI-CobaltStrike)
- [Identify trigger](#AMSI-Identifytrigger)
- [References](#AMSI-References)

# Overview

The Antimalware Scan Interface (AMSI) is an interface that allows anti-virus to scan scripting languages as they execute on Windows environments. This allows malicious strings and function calls to be detected in scripts even if the script is heavily obfuscated. When AMSI detects malicious script content it can cause the script to immediately halt execution (i.e. blocks execution of payloads in addition to raising an alert). AMSI is currently implemented for PowerShell, VBScript, JScript and VBA. AMSI is partially implemented for the .NET framework and some specific function calls are hooked (e.g. assemblies loaded at runtime get scanned).

# Anti-Virus Support For AMSI

AMSI only works when the installed anti-virus software has support for the interface. The following anti-virus software is known to support AMSI:

- AVG
- Bitdefender
- ESET
- Kaspersky ([version 2019+](https://forum.kaspersky.com/index.php?/topic/397333-2018-or-2019-antimalware-scan-interface-amsi-and-mppl/))
- Trend Micro
- Microsoft Defender
- Microsoft Defender ATP

# Bypass Techniques

## In Memory Patching

*An alternative: <https://www.blazeinfosec.com/post/tearing-amsi-with-3-bytes/>*

The most common way to bypass AMSI is in memory patching of the AmsiScanBuffer function to return clean results. There are several variations of this technique, well known implementations include [Rasta Mouse's](https://github.com/rasta-mouse/AmsiScanBufferBypass) and the [SharpSploit](https://github.com/cobbr/SharpSploit/blob/master/SharpSploit/Evasion/Amsi.cs) implementation.

A notable variation on this technique is [Donut](https://github.com/TheWover/donut). Donut can be used to inject .NET assemblies (or JScript/VBScript) into other processes and uses in memory patching to disable AMSI scanning of the loaded assembly. This is essentially a safety harness for injecting AMSI unsafe code into another process.

## PowerShell Reflection Method

![](e31bdeb0009f9a9bd8eae83810b02618e0ee2fe56ab3f2bf5ebce18de78ec821)

AMSI bypass in a single tweet.

The following PowerShell code can be used to set the *AmsiUtils.amsiInitFailed* property to true. Once this value has been set, AMSI will report all scanned content as clean.

```
[Ref].Assembly.GetType(‘System.Management.Automation.AmsiUtils’).GetField(‘amsiInitFailed’,’NonPublic,Static’).SetValue($null,$true)
```

**NOTE:** This method is only effective at preventing PowerShell scripts, cmdlets etc. from being scanned. It will not prevent AMSI from scanning the content of any .NET assemblies a PowerShell script may load. If an offensive PowerShell script makes use of loading an assembly, use an in memory patching technique instead of the reflection method.

For a more in-depth look at this technique and how it works, refer to the work of MDSec: <https://www.mdsec.co.uk/2018/06/exploring-powershell-amsi-and-logging-evasion/>

## PowerShell Version 2

Version 2 of PowerShell does not support AMSI and is commonly left installed on systems even when newer versions of PowerShell are also present.

You can start PowerShell v2 with a command line argument:

```
powershell.exe -version 2
```

or by setting the following at the top of a script:

```
Set-StrictMode -Version 2
```

# Unregistering AMSI Providers

If you have local administrator access to the system you can temporarily disable AMSI providers by renaming registry subkeys under:

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\AMSI\Providers\
HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Microsoft\AMSI\Providers
```

This means AMSI will no longer send data to registered AMSI providers (i.e. anti-virus software).

# Attach A Debugger

If you attach a debugger to process that has AMSI loaded you are able to intercept and prevent AMSI related calls. This can be achieved using [SharpBlock](https://github.com/CCob/SharpBlock) as documented by [Pentest Partners - Patchless AMSI bypass using SharpBlock](https://www.pentestpartners.com/security-blog/patchless-amsi-bypass-using-sharpblock/).

# Renaming executable to amsi.dll

## Renaming wscript.exe/cscript.exe to amsi.dll

[James Forshaw](https://tyranidslair.blogspot.com/2018/06/disabling-amsi-in-jscript-with-one.html) discovered that you can rename wscript.exe or cscript.exe to amsi.dll and then call amsi.dll as an executable. This prevents the loading of the real amsi.dll as an image named "amsi.dll" has already been loaded.

[OUTLAW KERERU](https://bitbucket.cybercx.com.au/projects/STATOOLS/repos/cosmic-aviary/browse/OUTLAWKERERU) is an internal implementation of this technique that can be used to wrap AMSI unsafe JScript and VBScript.

WARNING: This technique is now detected as suspicious behaviour in Windows Defender and will raise a behavioural alert (but not prevent execution of code):

![](393ddb35b02d99682fde0beea549e4efe6ba32da078e9f36b90618d142a0aa11)

## PowerShell

This technique is not usable with PowerShell as it prevents PowerShell from loading.

## .NET Assemblies

As with the cscript.exe/wscript.exe, it is possible to prevent AMSI from being loaded into a .NET assembly by naming the assembly to "amsi.dll". However, this approach will trigger a behavioural detection in Windows Defender.

# Cobalt Strike

Cobalt Strike has malleable C2 setting named amsi\_disable that can be set in the [post-ex](https://www.cobaltstrike.com/help-malleable-postex#postex) block to bypass AMSI via in memory patching for both PowerShell and .NET execution.

```
The amsi_disable option directs powerpick, execute-assembly, and psinject to patch the AmsiScanBuffer function before loading .NET or PowerShell code. This limits the Antimalware Scan Interface visibility into these capabilities.


post-ex {
        # disable AMSI in powerpick, execute-assembly, and psinject
        set amsi_disable "true";
}
```

# Identify trigger

[AMSITrigger](https://github.com/RythmStick/AMSITrigger) will identify all of the malicious strings in a powershell file, by repeatedly making calls to AMSI using AMSIScanBuffer, line by line. On receiving an AMSI\_RESULT\_DETECTED response code, the line will then be scrutinised to identify the individual triggers.

Subsequently, you can tamper/alter the payload accordingly.

Download code at: <https://github.com/RythmStick/AMSITrigger>

Download release version at: <https://github.com/RythmStick/AMSITrigger/releases/tag/v3>

```
# Against local file
.\AmsiTrigger.ps1 -i .\demo.ps1

# Against hosted powershell file
.\AmsiTrigger.ps1 -u http://server/payload.ps1
```

Rastamouse ThreatCheck can also be used for the same purpose:

<https://github.com/rasta-mouse/ThreatCheck>

# References

- [Microsoft - Antimalware Scan Interface](https://docs.microsoft.com/en-us/windows/desktop/amsi/antimalware-scan-interface-portal)
- [Microsoft - Office VBA + AMSI: Parting the veil on malicious macros](https://cloudblogs.microsoft.com/microsoftsecure/2018/09/12/office-vba-amsi-parting-the-veil-on-malicious-macros/)
- [Antimalware Scan Interface (AMSI) — A Red Team Analysis on Evasion](https://iwantmore.pizza/posts/amsi.html)
- [Outflank - Bypassing AMSI for VBA](https://outflank.nl/blog/2019/04/17/bypassing-amsi-for-vba/)
- [Context Information Security - AMSI Bypass](https://www.contextis.com/en/blog/amsi-bypass)
- [modexp - How Red Teams Bypass AMSI and WLDP for .NET Dynamic Code](https://modexp.wordpress.com/2019/06/03/disable-amsi-wldp-dotnet/)
- [Crawl3r - AMSI - Resurrecting the Dead](https://crawl3r.github.io/2020-05-22/AMSI_Resurrecting_the_dead)
- [S3cur3Th1sSh1t - Amsi-Bypass-Powershell](https://github.com/S3cur3Th1sSh1t/Amsi-Bypass-Powershell) (regularly updated meta-collection of bypass techniques)
- [Hunting for malicious strings using AmsiTrigger](https://www.rythmstick.net/posts/amsitrigger/)
- [B4rtik - Antimalware Scan Interface Provider for Persistence](https://b4rtik.github.io/posts/antimalware-scan-interface-provider-for-persistence/)
# Registry Persistence

- [Overview](#RegistryPersistence-Overview)
- [Run Keys](#RegistryPersistence-RunKeys)
  - [Permissions Required](#RegistryPersistence-PermissionsRequired)
  - [Trigger](#RegistryPersistence-Trigger)
  - [Abuse](#RegistryPersistence-Abuse)
  - [Public Knowledge](#RegistryPersistence-PublicKnowledge)
  - [References](#RegistryPersistence-References)
- [Remote Desktop - Startup Programs](#RegistryPersistence-RemoteDesktop-StartupPrograms)
  - [Permissions Required](#RegistryPersistence-PermissionsRequired.1)
  - [Trigger](#RegistryPersistence-Trigger.1)
  - [Abuse](#RegistryPersistence-Abuse.1)
  - [Public Knowledge](#RegistryPersistence-PublicKnowledge.1)

# Overview

The Windows Registry contains a large number of keys and values that can be manipulated to maintain persistence on a system.

[MITRE - ATT&CK - T1547: Boot or Logon Autostart Execution](https://attack.mitre.org/techniques/T1547/)

M[ITRE - ATT&CK - T1547.001: Registry Run Keys / Startup Folder](https://attack.mitre.org/techniques/T1547/001/)

# Run Keys

The most well known Registry persistence technique is adding values to creating "run" keys that automatically run executables during the login process.

## Permissions Required

User for per-user triggers, Local Administrator for all user triggers.

## Trigger

User logging into system - can be implemented at per-user level (HKCU) or all users level (HKLM).

## Abuse

Add a registry value to the desired run key location pointing to the executable you want to run. For example:

```
reg add HKCU\Software\Microsoft\Windows\CurrentVersion\Run\ /v LegitSoftware /d "C:\users\public\malware.exe"
```

## Public Knowledge

Yes - Run keys are widely known and have been abused by malware and APTs for decades. As such, this technique is often detected by anti-virus.

## References

- [Microsoft - Run and RunOnce Registry Keys](https://docs.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)
- [MITRE - ATT&CK - T1547.001: Registry Run Keys / Startup Folder](https://attack.mitre.org/techniques/T1547/001/)

# Remote Desktop - Startup Programs

Programs can be configured automatically start when a Remote Desktop session is established. Notably, this is used to automatically execute rdpclip.exe in a Remote Desktop session (but not start it during an interactive session). Citrix appears to also modify this registry value in some configurations.

A comma separated list of executables to run (relative to System32) are listed in the following location:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\Wds\rdpwd\StartupPrograms
```

By default the data of the StartupPrograms value is only rdpclip.

## Permissions Required

Local Administrator

## Trigger

Any new remote desktop session being established - Doesn't apply to users reconnecting to an established setting.

## Abuse

1. Plant an executable at C:\Windows\System32\malware.exe.
2. Update the StartupPrograms value to execute your executable:

```
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\Wds\rdpwd" /f /v StartupPrograms /d "rdpclip,malware"
```

## Public Knowledge

Yes - This is detected by Sysinternals Autoruns and well documented on the Internet. However, there doesn't seem to be any record of this this technique actually being used in the wild.
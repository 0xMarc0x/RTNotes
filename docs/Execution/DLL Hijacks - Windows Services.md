# DLL Hijacks - Windows Services

- [IKE and AuthIP IPsec Keying Modules (IKEEXT)](#DLLHijacksWindowsServices-IKEandAuthIPIPsecKeyingModules(IKEEXT))
  - [Details](#DLLHijacksWindowsServices-Details)
  - [Abuse](#DLLHijacksWindowsServices-Abuse)
  - [Public Knowledge](#DLLHijacksWindowsServices-PublicKnowledge)
- [Desktop Configuration Service (SessionEnv)](#DLLHijacksWindowsServices-DesktopConfigurationService(SessionEnv))
  - [Details](#DLLHijacksWindowsServices-Details.1)
  - [Abuse](#DLLHijacksWindowsServices-Abuse.1)
  - [Public Knowledge](#DLLHijacksWindowsServices-PublicKnowledge.1)

# IKE and AuthIP IPsec Keying Modules (IKEEXT)

## Details

```
Executable: svchost.exe -k netsvcs
File Path: C:\Windows\System32
User: SYSTEM
Architecture: x64
Operating Systems: Windows 7 / Windows 10 (but only old versions?)
Versions Tested: ???
```

```
DLL: wlbsctrl.dll
File Path: C:\Windows\System32\wlbsctrl.dll (doesn't exist by default)
Exports: n/a (DllMain)
```

## Abuse

1. Plant malicious wlbsctrl.dll in C:\Windows\system32\ directory
2. Restart Service

## Public Knowledge

Yes - [SpectreOps - Lateral Movement — SCM and DLL Hijacking Primer](https://posts.specterops.io/lateral-movement-scm-and-dll-hijacking-primer-d2f61e8ab992)

# Desktop Configuration Service (SessionEnv)

## Details

```
Executable: svchost.exe -k sessionenv
File Path: C:\Windows\System32
User: SYSTEM
Architecture: x64
Operating Systems: Windows 10
Versions Tested: ???
```

```
DLL: TSMSISrv.dll
File Path: C:\Windows\System32\TSMSISrv.dll (doesn't exist by default)
Exports: StartComponent, StopComponent, OnSessionChange, Refresh
Triggers: StartComponent (1x)
```

```
DLL: TSVIPSrv.dll
File Path: C:\Windows\System32\TSVIPSrv.dll (doesn't exist by default)
Exports: n/a (DllMain)
```

## Abuse

1. Plant malicious TSMSISrv.dll or TSVIPSrv.dll in C:\Windows\system32\ directory
2. Restart Service

## Public Knowledge

Yes - [SpectreOps - Lateral Movement — SCM and DLL Hijacking Primer](https://posts.specterops.io/lateral-movement-scm-and-dll-hijacking-primer-d2f61e8ab992)
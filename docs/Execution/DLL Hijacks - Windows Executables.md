# DLL Hijacks - Windows Executables

- [CTF Loader (ctfmon.exe)](#DLLHijacksWindowsExecutables-CTFLoader(ctfmon.exe))
  - [Details](#DLLHijacksWindowsExecutables-Details)
  - [Abuse](#DLLHijacksWindowsExecutables-Abuse)
  - [Public Knowledge](#DLLHijacksWindowsExecutables-PublicKnowledge)
- [Device Display Object Diagnostics (ddodiag.exe)](#DLLHijacksWindowsExecutables-DeviceDisplayObjectDiagnostics(ddodiag.exe))
  - [Details](#DLLHijacksWindowsExecutables-Details.1)
  - [Abuse](#DLLHijacksWindowsExecutables-Abuse.1)
  - [Public Knowledge](#DLLHijacksWindowsExecutables-PublicKnowledge.1)
- [Dism Image Servicing Utility (Dism.exe)](#DLLHijacksWindowsExecutables-DismImageServicingUtility(Dism.exe))
  - [Details](#DLLHijacksWindowsExecutables-Details.2)
  - [Abuse](#DLLHijacksWindowsExecutables-Abuse.2)
  - [Public Knowledge](#DLLHijacksWindowsExecutables-PublicKnowledge.2)
- [Package Inspector (PackageInspector.exe)](#DLLHijacksWindowsExecutables-PackageInspector(PackageInspector.exe))
  - [Details](#DLLHijacksWindowsExecutables-Details.3)
  - [Abuse](#DLLHijacksWindowsExecutables-Abuse.3)
  - [Public Knowledge](#DLLHijacksWindowsExecutables-PublicKnowledge.3)
- [Recovery Agent (ReAgentC.exe)](#DLLHijacksWindowsExecutables-RecoveryAgent(ReAgentC.exe))
  - [Details](#DLLHijacksWindowsExecutables-Details.4)
  - [Abuse](#DLLHijacksWindowsExecutables-Abuse.4)
  - [Public Knowledge](#DLLHijacksWindowsExecutables-PublicKnowledge.4)

# CTF Loader (ctfmon.exe)

## Details

```
Executable: ctfmon.exe
File Path: C:\Windows\System32
Architecture: x64
Operating Systems: Windows 10
Versions Tested: 10.0.18362.1
```

```

```

```
DLL: MsCtfMonitor.dll
Exports: DoMsCtfMonitor
Triggers: DoMsCtfMonitor (1x)
```

```

```

## Abuse

1. Copy ctfmon.exe to your working directory
2. Plant malicious MsCtfMonitor.dll in your working directory
3. Execute ctfmon.exe

## Public Knowledge

Yes - Listed as a hijacking candidate on [Wietze Beukema - Hijacking DLLs in Windows](https://www.wietzebeukema.nl/blog/hijacking-dlls-in-windows).

# Device Display Object Diagnostics (ddodiag.exe)

## Details

```
Executable: ddodiag.exe
File Path: C:\Windows\System32
Architecture: x64
Operating Systems: Windows 10
Versions Tested: 10.0.18362.1
```

```
DLL: XmlLite.dll
Exports: CreateXmlReader, CreateXmlWriter
Triggers: CreateXmlReader (1x)
```

## Abuse

1. Copy ddodiag.exe to your working directory
2. Plant malicious XmlLite.dll in your working directory
3. Execute ddodiag.exe\_

## Public Knowledge

Yes - Listed as a hijacking candidate on [Wietze Beukema - Hijacking DLLs in Windows](https://www.wietzebeukema.nl/blog/hijacking-dlls-in-windows).

# Dism Image Servicing Utility (Dism.exe)

## Details

```
Executable: Dism.exe
File Path: C:\Windows\System32
Architecture: x64
Operating Systems: Windows 7 / Windows 10
Versions Tested: 10.0.0.18362.900
```

```
DLL: DismCore.dll
Exports: DllGetClassObject
Triggers: DllGetClassObject (1x)
```

## Abuse

1. Copy Dism.exe to your working directory
2. Plant malicious DismCore.dll in your working directory
3. Execute Dism.exe

## Public Knowledge

Yes - Used in publicly available DLL hijacking tool [FireEye - DueDLLigence](https://github.com/fireeye/DueDLLigence)

# Package Inspector (PackageInspector.exe)

## Details

```
Executable: PackageInspector.exe
File Path: C:\Windows\System32
Architecture: x64
Operating Systems: Windows 10
Versions Tested: 10.0.18362.1
```

```
DLL: SLC.dll
Exports: SLGetWindowsInformationDWORD
Triggers: SLGetWindowsInformationDWORD (1x)
```

## Abuse

1. Copy PackageInspector.exe to your working directory
2. Plant malicious SLC.dll in your working directory
3. Execute PackageInspector.exe

## Public Knowledge

Yes - Listed as a hijacking candidate on [Wietze Beukema - Hijacking DLLs in Windows](https://www.wietzebeukema.nl/blog/hijacking-dlls-in-windows).

# Recovery Agent (ReAgentC.exe)

## Details

```
Executable: ReAgentC.exe
File Path: C:\Windows\System32
Architecture: x64
Operating Systems: Windows 10
Versions Tested: 10.0.18362.1
```

```
DLL: ReAgent.dll
Exports: WinRE_Specialize, WinRE_Specialize_Offline, WinReClearOemImagePath, WinReRestoreConfigAfterPBR, WinRECheckGuid, WinREUseNewPBRImage, WinRE_Generalize, WinReAddTrustedBootApp, WinReClearBootApp, WinReClearError, WinReConfigureTask, WinReCopyDiagnosticFiles, WinReCopyLogFilesToRamdisk, WinReCreateLogInstance, WinReCreateLogInstanceEx, WinReDeleteLogFiles, WinReGetConfig, WinReGetCustomization, WinReGetError, WinReGetLogDirPath, WinReGetTrustedBootApps, WinReGetWIMInfo, WinReHashBootApp, WinReHashWimFile, WinReInitiateOfflineScanning, WinReInstall, WinReInstallOnTargetOS, WinReIsInstalledOnSystemPartition, WinReIsWimBootEnabled, WinReIsWinPE, WinReOobeInstall, WinReOpenLogInstance, WinRePostBCDRepair, WinReQueueRecoveryBoot, WinReReinstall, WinReRemoveTrustedBootApp, WinReRepair, WinReRestoreLogFiles, WinReSetBootApp, WinReSetConfig, WinReSetCustomization, WinReSetError, WinReSetNarratorScheduled, WinReSetRecoveryAction, WinReSetTriggerFile, WinReSetupBackupWinRE, WinReSetupCheckWinRE, WinReSetupInstall, WinReSetupMigrateData, WinReSetupRestoreWinREEx, WinReSetupSetImage, WinReUnInstall, WinReUpdateLogInstance, WinReValidateRecoveryWim, WinReValidateWimFile, winreFindInstallMedia, winreGetBinaryArch
Triggers: WinReGetError (2x)
```

## Abuse

1. Copy ReAgentC.exe to your working directory
2. Plant malicious ReAgent.dll in your working directory
3. Execute ReAgentC.exe

## Public Knowledge

Yes - Listed as a hijacking candidate on [Wietze Beukema - Hijacking DLLs in Windows](https://www.wietzebeukema.nl/blog/hijacking-dlls-in-windows) but doesn't include full details of exports needed.
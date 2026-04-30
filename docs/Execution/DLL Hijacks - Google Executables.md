# DLL Hijacks - Google Executables

- [Google Updater (GoogleUpdater.exe)](#DLLHijacksGoogleExecutables-GoogleUpdater(GoogleUpdater.exe))
  - [Details](#DLLHijacksGoogleExecutables-Details)
  - [Abuse](#DLLHijacksGoogleExecutables-Abuse)
  - [Public Knowledge](#DLLHijacksGoogleExecutables-PublicKnowledge)

# Google Updater (GoogleUpdater.exe)

## Details

```
Executable: GoogleUpdater.exe
File Path: C:\Program Files (x86)\Google\Update\X.X.X.X\GoogleUpdate.exe
Architecture: x86
Operating Systems: Windows 7 / Windows 10
Versions Tested: 1.3.35.452
```

```
DLL: goopdate.dll
Exports: n/a (DllMain)
```

## Abuse

1. Copy GoogleUpdater.exe to your working directory
2. Plant malicious goopdate.dll in your working directory
3. Execute GoogleUpdater.exe

## Public Knowledge

Yes - Widely used by malware and APT groups (e.g. COBALT KITTY).